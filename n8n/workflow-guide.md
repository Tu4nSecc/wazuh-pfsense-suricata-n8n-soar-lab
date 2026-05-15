# n8n SOAR Workflow Guide

## 1. Deploy n8n

```bash
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
```

```bash
mkdir -p ~/n8n-enterprise
cd ~/n8n-enterprise
cp /path/to/this-repo/n8n/docker-compose.yml .
cp /path/to/this-repo/n8n/.env.example .env
nano .env
docker compose up -d
docker compose logs -f
```

Open `http://N8N_HOST:5050`, create the first admin account, then build the workflow below.

## 2. Workflow Nodes

| Step | Node | Purpose |
| --- | --- | --- |
| 1 | Webhook | Receive Wazuh JSON alerts on `POST /webhook/wazuh-alert`. |
| 2 | Edit Fields / Set | Extract `attacker_ip`, `target_ip`, `alert_level`, `alert_description`. |
| 3 | IF | Continue only when `alert_level >= 8`. |
| 4 | HTTP Request - VirusTotal | Enrich source IP reputation. |
| 5 | HTTP Request - OpenRouter | Ask AI to classify and end with `[BLOCK]`, `[ALERT]`, or `[IGNORE]`. |
| 6 | Switch | Route by AI keyword. |
| 7 | SSH - pfSense | Block IP with `easyrule block opt1 <attacker_ip>`. |
| 8 | Telegram | Send SOC alert with AI report. |
| 9 | PostgreSQL | Store evidence for daily reporting. |

## 3. Webhook

- HTTP Method: `POST`
- Path: `wazuh-alert`
- Test URL example: `http://N8N_HOST:5050/webhook-test/wazuh-alert`
- Production URL example: `http://N8N_HOST:5050/webhook/wazuh-alert`

Test with:

```bash
curl -X POST http://N8N_HOST:5050/webhook-test/wazuh-alert \
  -H "Content-Type: application/json" \
  -d @n8n/test-wazuh-alert.json
```

## 4. Edit Fields

Create four fields:

| Name | Expression |
| --- | --- |
| `attacker_ip` | `{{ $json.body._source.data.srcip }}` |
| `target_ip` | `{{ $json.body._source.data.dstip }}` |
| `alert_level` | `{{ $json.body._source.rule.level }}` |
| `alert_description` | `{{ $json.body._source.rule.description }}` |

## 5. IF Filter

- Value 1: `{{ $json.alert_level }}`
- Operation: larger or equal
- Value 2: `8`

## 6. VirusTotal HTTP Request

- Method: `GET`
- URL: `https://www.virustotal.com/api/v3/ip_addresses/{{ $json.attacker_ip }}`
- Header: `x-apikey: <VIRUSTOTAL_API_KEY>`

## 7. OpenRouter HTTP Request

- Method: `POST`
- URL: `https://openrouter.ai/api/v1/chat/completions`
- Header: `Authorization: Bearer <OPENROUTER_API_KEY>`
- Header: `Content-Type: application/json`
- Body: use `n8n/openrouter-body-template.json`

## 8. Switch

Use `{{ $json.choices[0].message.content }}` as the input value and create three routing rules:

| Condition | Output |
| --- | --- |
| contains `[BLOCK]` | `Block IP` |
| contains `[ALERT]` | `Telegram` |
| contains `[IGNORE]` | `Skip` |

## 9. pfSense SSH Block

Use an SSH node on the `Block IP` output.

```bash
easyrule block opt1 {{ $('Edit Fields').item.json.attacker_ip }}
```

Replace `opt1` if the Suricata/pfSense interface name is different.

## 10. Telegram

Use the Telegram node with a bot token and chat ID stored in n8n credentials. Do not commit real tokens. The message body is in `n8n/telegram-message-template.txt`.

## 11. Daily SOC Report

Create a second workflow:

- Schedule Trigger: every day at `23:59`.
- PostgreSQL: query stored evidence.
- OpenRouter or template node: summarize incidents.
- Telegram or email: send the daily report.

