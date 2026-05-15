# Wazuh + pfSense Suricata + n8n SOAR Lab

Triển khai lab giám sát an ninh mạng cho Windows Server/Active Directory bằng pfSense Suricata, Wazuh SIEM và n8n SOAR. Luồng chính: Suricata phát hiện tấn công, pfSense gửi log về Wazuh, Wazuh đẩy alert sang n8n, n8n làm giàu dữ liệu bằng VirusTotal/OpenRouter, sau đó gửi Telegram và có thể tự động block IP trên pfSense.

## Kiến trúc

![cybersecurity architecture diagram](assets/screenshots/image5.png)
## Môi trường lab

| Thành phần | Vai trò |
| --- | --- |
| pfSense | Firewall/router, chạy Suricata ở interface DMZ/LAN. |
| Suricata | IDS phát hiện 100 kịch bản Windows AD qua SID `4000001` đến `4000100`. |
| Wazuh Manager | SIEM nhận log, decode alert Suricata và phân loại level. |
| n8n | SOAR workflow nhận webhook, phân tích, điều phối phản hồi. |
| Windows Server/AD | Mục tiêu lab, ví dụ `192.168.10.10`. |
| Telegram | Kênh cảnh báo cho SOC/admin. |

## Cấu trúc repository

```text
.
├── README.md
├── assets/
│   └── screenshots/
│       ├── image.png
│       ├── image1.png
│       ├── image2.png
│       ├── image3.png
│       └── image4.png
├── configs/
│   ├── suricata/
│   │   └── windows-ad.rules
│   └── wazuh/
│       ├── local_decoder.xml
│       ├── local_rules.xml
│       └── ossec-integration.xml
└── n8n/
    ├── .env.example
    ├── docker-compose.yml
    ├── openrouter-body-template.json
    ├── telegram-message-template.txt
    ├── test-wazuh-alert.json
    └── workflow-guide.md
```

## Kết quả triển khai

### Wazuh nhận alert Suricata

![Wazuh Suricata alerts](assets/screenshots/image.png)

### n8n xử lý workflow SOAR

![n8n workflow executions](assets/screenshots/image1.png)

### pfSense Suricata phát hiện rule

![pfSense Suricata alert](assets/screenshots/image2.png)

### Telegram nhận cảnh báo tự động

![Telegram SOC alert](assets/screenshots/image3.png)

### NetMon AD validation console

![NetMon AD validation console](assets/screenshots/image4.png)

## 1. Cấu hình Suricata trên pfSense

1. Vào `Services > Suricata > Interfaces`, bật Suricata trên interface giám sát, ví dụ `DMZ`.
2. Vào tab `Files` hoặc rule custom của interface.
3. Thêm nội dung từ:

```text
configs/suricata/windows-ad.rules
```

4. Reload/restart Suricata.
5. Kiểm tra tab `Alerts` để xác nhận các SID `4000001` - `4000100` xuất hiện khi chạy kịch bản test.

## 2. Cấu hình Wazuh decode log Suricata/pfSense

Trên Wazuh Manager:

```bash
sudo cp configs/wazuh/local_decoder.xml /var/ossec/etc/decoders/local_decoder.xml
sudo cp configs/wazuh/local_rules.xml /var/ossec/etc/rules/local_rules.xml
sudo systemctl restart wazuh-manager
```

Kiểm tra rule:

```bash
sudo /var/ossec/bin/wazuh-logtest
```

Logic chính:

- Rule `100050`: bắt mọi alert được decode bởi `suricata-pfsense`, level `8`.
- Rule `100060`: Recon/Enumeration, level `8`.
- Rule `100061`: Policy/Exfiltration, level `10`.
- Rule `100062`: Web/IIS attacks, level `10`.
- Rule `100063`: DoS/Flood, level `10`.
- Rule `100064`: Admin/Lateral Movement, level `11`.
- Rule `100065`: Malware/Post-Exploitation/C2, level `13`.
- Rule `100080`: phát hiện Mimikatz qua Sysmon, level `13`.

## 3. Kết nối Wazuh sang n8n

Thêm block trong `configs/wazuh/ossec-integration.xml` vào `/var/ossec/etc/ossec.conf`:

```xml
<integration>
  <name>custom-webhook</name>
  <hook_url>http://N8N_HOST:5050/webhook/wazuh-alert</hook_url>
  <level>8</level>
  <alert_format>json</alert_format>
</integration>
```

Restart Wazuh:

```bash
sudo systemctl restart wazuh-manager
```

## 4. Triển khai n8n

```bash
cd n8n
cp .env.example .env
nano .env
docker compose up -d
docker compose logs -f
```

Truy cập:

```text
http://N8N_HOST:5050
```

Chi tiết từng node nằm trong [n8n/workflow-guide.md](n8n/workflow-guide.md).

## 5. Workflow n8n

Chuỗi node:

```text
Webhook
  -> Edit Fields / Set
  -> IF alert_level >= 8
  -> HTTP Request VirusTotal
  -> HTTP Request OpenRouter AI
  -> Switch [BLOCK]/[ALERT]/[IGNORE]
  -> SSH pfSense easyrule block
  -> Telegram
  -> PostgreSQL evidence logging
```

Các field được tách từ Wazuh JSON:

| Field | n8n expression |
| --- | --- |
| `attacker_ip` | `{{ $json.body._source.data.srcip }}` |
| `target_ip` | `{{ $json.body._source.data.dstip }}` |
| `alert_level` | `{{ $json.body._source.rule.level }}` |
| `alert_description` | `{{ $json.body._source.rule.description }}` |

## 6. Test webhook

Trong n8n, bật `Listen for test event`, sau đó chạy:

```bash
curl -X POST http://N8N_HOST:5050/webhook-test/wazuh-alert \
  -H "Content-Type: application/json" \
  -d @n8n/test-wazuh-alert.json
```

Kỳ vọng:

- n8n nhận event ở node Webhook.
- Edit Fields tách được IP nguồn/đích và level.
- IF cho alert level `>= 8` đi tiếp.
- VirusTotal trả dữ liệu reputation.
- OpenRouter trả báo cáo SOC và keyword cuối.
- Switch rẽ sang `Block IP`, `Telegram` hoặc `Skip`.

## 7. Tự động block IP trên pfSense

Ở nhánh `[BLOCK]`, dùng SSH node chạy:

```bash
easyrule block opt1 {{ $('Edit Fields').item.json.attacker_ip }}
```

Nếu interface Suricata không phải `opt1`, thay bằng interface tương ứng trên pfSense.

## 8. Lưu ý bảo mật trước khi push GitHub

- Không commit file Word gốc, `.env`, API key, Telegram bot token hoặc chat ID.
- Các token từng nằm trong tài liệu lab nên được rotate trước khi dùng tiếp.
- Đổi mật khẩu mặc định pfSense, không giữ `root/pfsense`.
- Nếu n8n expose ra mạng ngoài, bật HTTPS/reverse proxy và `N8N_SECURE_COOKIE=true`.
- Giới hạn IP được phép gọi webhook nếu triển khai ngoài lab.

## 9. Tài liệu kèm theo

- Wazuh decoder: [configs/wazuh/local_decoder.xml](configs/wazuh/local_decoder.xml)
- Wazuh rules: [configs/wazuh/local_rules.xml](configs/wazuh/local_rules.xml)
- Wazuh integration: [configs/wazuh/ossec-integration.xml](configs/wazuh/ossec-integration.xml)
- Suricata Windows AD rules: [configs/suricata/windows-ad.rules](configs/suricata/windows-ad.rules)
- n8n guide: [n8n/workflow-guide.md](n8n/workflow-guide.md)
