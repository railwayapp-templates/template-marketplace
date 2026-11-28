# Deploy TrendRadar v6 AI News and Trend Monitor on Railway

Track trends on Chinese and global platforms with AI summaries and alerts.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/trendradar-v6-ai-news-and-trend-monitor)

## About

TrendRadar is an open-source trend monitor. On a schedule it collects trending lists from Chinese platforms such as Weibo, Zhihu, Douyin and Baidu plus any RSS feeds you add, keeps what matches your keywords, writes an HTML report, optionally adds an AI summary, and pushes the result to your chat or phone.

This community template runs TrendRadar 6.11.0 the way upstream's Docker setup intends: one long-running container whose built-in scheduler crawls every 30 minutes, plus once at boot. Config and reports live on a volume, the daily SQLite history in a Railway Bucket. A private newsnow service supplies the hot lists, so you do not depend on the shared public API. The report pages sit behind a generated login, and the optional MCP server lets AI assistants search your collected news with a bearer token. No API key is needed to start.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| trendradar-mcp | [baranberkay96/trendradar-railway](https://github.com/baranberkay96/trendradar-railway) (branch: main) (root: /services/mcp) | Worker |
| newsnow | `ghcr.io/ourongxing/newsnow:v0.0.41` | Worker |
| gateway | [baranberkay96/trendradar-railway](https://github.com/baranberkay96/trendradar-railway) (branch: main) (root: /services/gateway) | Web service |
| trendradar | [baranberkay96/trendradar-railway](https://github.com/baranberkay96/trendradar-railway) (branch: main) (root: /services/trendradar) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | trendradar-mcp | - | Timezone, same as the trendradar service. |
| `PORT` | trendradar-mcp | 3333 | Port of the MCP server (streamable HTTP at /mcp, healthcheck /healthz). |
| `BARK_URL` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `EMAIL_TO` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `TIMEZONE` | trendradar-mcp | - | TrendRadar timezone, same as the trendradar service. |
| `MCP_TOKEN` | trendradar-mcp | (secret) | Bearer token every MCP request must send (Authorization: Bearer {token}). Generated at deploy. |
| `S3_REGION` | trendradar-mcp | - | Railway Bucket region (auto). |
| `EMAIL_FROM` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `NTFY_TOKEN` | trendradar-mcp | (secret) | Same as trendradar (used by the send_notification tool). |
| `NTFY_TOPIC` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `CONFIG_YAML` | trendradar-mcp | - | Same config.yaml override as the trendradar service (empty = defaults). |
| `AI_INTERESTS` | trendradar-mcp | - | Same AI interests file as the trendradar service (empty = defaults). |
| `MCP_SYNC_DAYS` | trendradar-mcp | 30 | Days of crawler history copied from the Bucket for the MCP tools. |
| `EMAIL_PASSWORD` | trendradar-mcp | (secret) | Same as trendradar (used by the send_notification tool). |
| `S3_BUCKET_NAME` | trendradar-mcp | - | S3 bucket name of the Railway Bucket. |
| `CONFIG_LANGUAGE` | trendradar-mcp | - | Same starting config as the trendradar service. |
| `EMAIL_SMTP_PORT` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `FREQUENCY_WORDS` | trendradar-mcp | - | Same keyword groups as the trendradar service (empty = defaults). |
| `NTFY_SERVER_URL` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `S3_ENDPOINT_URL` | trendradar-mcp | - | S3 endpoint of the template's Railway Bucket. |
| `WEWORK_MSG_TYPE` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `S3_ACCESS_KEY_ID` | trendradar-mcp | - | Railway Bucket access key id. |
| `TELEGRAM_CHAT_ID` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `EMAIL_SMTP_SERVER` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `MCP_SYNC_INTERVAL` | trendradar-mcp | 300 | Seconds between Bucket syncs (today's database changes after every crawl). |
| `PLATFORMS_API_URL` | trendradar-mcp | - | Hot-list API for the trigger_crawl tool, same as the trendradar service. |
| `SLACK_WEBHOOK_URL` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `FEISHU_WEBHOOK_URL` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `TELEGRAM_BOT_TOKEN` | trendradar-mcp | (secret) | Same as trendradar (used by the send_notification tool). |
| `WEWORK_WEBHOOK_URL` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `GENERIC_WEBHOOK_URL` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `DINGTALK_WEBHOOK_URL` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `S3_SECRET_ACCESS_KEY` | trendradar-mcp | (secret) | Railway Bucket secret key. |
| `GENERIC_WEBHOOK_TEMPLATE` | trendradar-mcp | - | Same as trendradar (used by the send_notification tool). |
| `HOST` | newsnow | :: | Listen on all IPv4 and IPv6 addresses (dual stack) for the private network. |
| `PORT` | newsnow | 4444 | Port of the newsnow API (private only; healthcheck /api/latest). |
| `NODE_ENV` | newsnow | production | Node.js production mode. |
| `INIT_TABLE` | newsnow | true | Create newsnow's cache table on start. |
| `ENABLE_CACHE` | newsnow | true | Cache each source for its refresh interval (about 10 minutes), which also rate-limits calls to the source sites. |
| `PRODUCTHUNT_API_TOKEN` | newsnow | (secret) | Optional. Product Hunt API token, only needed if you add the producthunt source to your platforms. |
| `PORT` | gateway | 8080 | Port Caddy listens on; the public domain and Railway's healthcheck use it. |
| `MCP_URL` | gateway | - | Informational: the URL to put in your MCP client, with the trendradar-mcp MCP_TOKEN as bearer token. |
| `MCP_UPSTREAM` | gateway | - | Private host:port of the trendradar-mcp service; empty makes /mcp answer 404. |
| `REPORTS_PUBLIC` | gateway | false | true removes the login from the report pages (the MCP route keeps its token). Reports show your keyword interests. |
| `REPORTS_PASSWORD` | gateway | (secret) | Report password, generated at deploy (at least 12 characters). Change it here and redeploy the gateway. |
| `REPORTS_UPSTREAM` | gateway | - | Private host:port of the trendradar report server. |
| `REPORTS_USERNAME` | gateway | (secret) | Login name for the report pages (HTTP basic auth). Letters, digits and . _ @ - only. |
| `TZ` | trendradar | UTC | IANA timezone (e.g. Europe/Istanbul, Asia/Shanghai) for the container clock and CRON_SCHEDULE. |
| `PORT` | trendradar | 8080 | Port of the private report server (also Railway's healthcheck port). The gateway proxies to it. |
| `AI_MODEL` | trendradar | - | Optional. LiteLLM model id provider/model, e.g. deepseek/deepseek-v4-flash (config default), openai/gpt-4o or gemini/gemini-2.5-flash. |
| `BARK_URL` | trendradar | - | Optional. Bark push URL (iOS), https://api.day.app/{device_key}. |
| `EMAIL_TO` | trendradar | - | Optional. Recipient address(es), comma separated. |
| `TIMEZONE` | trendradar | - | TrendRadar timezone for report dates, file names and push windows. Follows TZ. |
| `S3_REGION` | trendradar | - | Railway Bucket region (auto). |
| `AI_API_KEY` | trendradar | (secret) | Optional. LLM API key for AI analysis, translation and the AI filter (LiteLLM). AI stays off while this is empty. |
| `EMAIL_FROM` | trendradar | - | Optional. Sender address for email reports. Outbound SMTP works only on Railway Pro; prefer a webhook channel. |
| `NTFY_TOKEN` | trendradar | (secret) | Optional. ntfy access token for protected topics. |
| `NTFY_TOPIC` | trendradar | - | Optional. ntfy topic to push to. |
| `AI_API_BASE` | trendradar | - | Optional. OpenAI-compatible endpoint (e.g. OpenRouter, a proxy or Ollama); prefix AI_MODEL with openai/ when you use it. |
| `CONFIG_YAML` | trendradar | - | Optional. Full contents of config.yaml (platforms, RSS feeds, report mode, AI options). Replaces the file on every boot. |
| `AI_INTERESTS` | trendradar | - | Optional. Full contents of ai_interests.txt, used when the AI filter is on (filter.method: ai). |
| `CONFIG_RESEED` | trendradar | false | true copies the default config files again on the next boot (old ones backed up on the volume). Set back to false afterwards. |
| `CRON_SCHEDULE` | trendradar | */30 * * * * | Five-field crontab for crawls (supercronic inside the container). Digits, * / , - and spaces only. |
| `IMMEDIATE_RUN` | trendradar | true | Run one crawl at every boot, so a report exists right after deploy. |
| `EMAIL_PASSWORD` | trendradar | (secret) | Optional. SMTP password or app password for EMAIL_FROM. |
| `S3_BUCKET_NAME` | trendradar | - | S3 bucket name of the Railway Bucket. |
| `CONFIG_LANGUAGE` | trendradar | en | Starting config: en (English config and labels) or zh (upstream Chinese config). Applied on first boot or with CONFIG_RESEED. |
| `EMAIL_SMTP_PORT` | trendradar | - | Optional. SMTP port; auto-detected when empty. |
| `FREQUENCY_WORDS` | trendradar | - | Optional. Full contents of frequency_words.txt (your keyword groups). Replaces the file on every boot. |
| `NTFY_SERVER_URL` | trendradar | - | Optional. ntfy server URL; empty uses https://ntfy.sh. |
| `S3_ENDPOINT_URL` | trendradar | - | S3 endpoint of the template's Railway Bucket. |
| `SCHEDULE_PRESET` | trendradar | - | Optional. Schedule preset when SCHEDULE_ENABLED=true: always_on, morning_evening, office_hours or night_owl. |
| `STORAGE_BACKEND` | trendradar | remote | remote keeps the daily SQLite history in the Railway Bucket (the MCP service reads it from there); local keeps it on the volume. |
| `WEWORK_MSG_TYPE` | trendradar | - | Optional. WeCom message type: markdown (group bot, default) or text (personal WeChat via a WeCom app). |
| `S3_ACCESS_KEY_ID` | trendradar | - | Railway Bucket access key id. |
| `SCHEDULE_ENABLED` | trendradar | - | Optional. true turns on upstream's push schedule (timeline.yaml); empty keeps the config default (off: push after every crawl). |
| `TELEGRAM_CHAT_ID` | trendradar | - | Optional. Telegram chat id that receives the pushes (same count as tokens). |
| `AI_FILTER_ENABLED` | trendradar | - | Optional. true switches the hot-list filter from keywords to AI interest classification (costs tokens every run). |
| `EMAIL_SMTP_SERVER` | trendradar | - | Optional. SMTP host; auto-detected from EMAIL_FROM when empty. |
| `PLATFORMS_API_URL` | trendradar | - | Hot-list API. Default: the private newsnow service. Set https://newsnow.busiyi.world/api/s to use the public instance instead. |
| `SLACK_WEBHOOK_URL` | trendradar | - | Optional. Slack incoming webhook URL. |
| `FEISHU_WEBHOOK_URL` | trendradar | - | Optional. Feishu / Lark bot webhook URL. |
| `TELEGRAM_BOT_TOKEN` | trendradar | (secret) | Optional. Telegram bot token from @BotFather. Set together with TELEGRAM_CHAT_ID; several accounts separated by ;. |
| `WEWORK_WEBHOOK_URL` | trendradar | - | Optional. WeCom (WeChat Work) bot webhook URL. |
| `AI_ANALYSIS_ENABLED` | trendradar | - | Optional. true/false. Empty = on when AI_API_KEY is set. AI briefing in each report and push. |
| `GENERIC_WEBHOOK_URL` | trendradar | - | Optional. Generic webhook URL (Discord, Matrix, IFTTT, n8n and others). |
| `DINGTALK_WEBHOOK_URL` | trendradar | - | Optional. DingTalk bot webhook URL. |
| `S3_SECRET_ACCESS_KEY` | trendradar | (secret) | Railway Bucket secret key. |
| `REPORT_RETENTION_DAYS` | trendradar | 30 | Days of dated HTML report snapshots kept on the volume (pruned daily). 0 keeps everything. |
| `AI_TRANSLATION_ENABLED` | trendradar | - | Optional. true/false. Empty = on when AI_API_KEY is set. Translates RSS and standalone titles. |
| `AI_TRANSLATION_LANGUAGE` | trendradar | - | Optional. Target language for AI translation (config default English). |
| `GENERIC_WEBHOOK_TEMPLATE` | trendradar | - | Optional. JSON body for the generic webhook with {title} and {content} placeholders, e.g. {"content": "{content}"} for Discord. |

## Configuration

- **Healthcheck:** `/healthz`
- **Healthcheck:** `/api/latest`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation · **Tags:** trendradar, news, trends, monitoring, rss · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/trendradar-v6-ai-news-and-trend-monitor)
