# Deploy AstrBot IM Agent Hub on Railway

AI agent chatbot for Telegram, Discord, Slack, QQ with a secured WebUI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/astrbot-im-agent-hub)

## About

AstrBot is an open source AI agent and chatbot framework. It connects large language models to messaging platforms such as Telegram, Discord, Slack, QQ, WeCom and Lark, and manages everything from one WebUI: providers, personas, plugins, knowledge bases, MCP tools, scheduled tasks and conversation history.

Hosting AstrBot is a single container. This template uses the official `soulter/astrbot:v4.29.4` image with a Railway volume mounted at `/AstrBot/data`, the same layout as the upstream Docker Compose file. That volume holds the configuration file, the SQLite databases, installed plugins and their Python packages, so everything survives redeploys. `PORT` and `DASHBOARD_PORT` are pinned to 6185 so Railway's healthcheck reaches `/api/stat/start-time` on the right port. The WebUI is protected from the first boot: Railway generates `ASTRBOT_DASHBOARD_INITIAL_PASSWORD`, AstrBot uses it as the first password for the `astrbot` user, and then requires you to pick your own username and password. There is no fixed default login and no open setup page.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| AstrBot | `soulter/astrbot:v4.29.4` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Optional. Container time zone, for example Europe/Berlin. Upstream compose uses Asia/Shanghai. The bot's own time zone setting lives in the WebUI config. |
| `PORT` | 6185 | Port Railway's healthcheck and edge proxy probe. Must equal DASHBOARD_PORT (6185). AstrBot itself does not read PORT. |
| `DASHBOARD_HOST` | 0.0.0.0 | Bind address of the WebUI (Hypercorn). Overrides dashboard.host in data/cmd_config.json. Keep 0.0.0.0: a loopback value here would also make the unauthenticated first run setup endpoint eligible. |
| `DASHBOARD_PORT` | 6185 | Port the AstrBot WebUI and HTTP API listen on. Overrides dashboard.port in data/cmd_config.json. Keep equal to PORT. |
| `ASTRBOT_DISABLE_METRICS` | 0 | Optional. Set to 1 to turn off AstrBot's anonymous usage metrics upload. 0 keeps the upstream default (enabled). |
| `ASTRBOT_DASHBOARD_INITIAL_PASSWORD` | (secret) | Initial WebUI password, generated at deploy and used only on the first boot of an empty volume. Sign in as user astrbot with this value; AstrBot then makes you choose your own username and password, after which this variable is no longer used. Needs 8+ characters with upper case, lower case and a digit; the Aa1 suffix guarantees that. |

## Configuration

- **Healthcheck:** `/api/stat/start-time`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/AstrBot/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/astrbot-im-agent-hub)
