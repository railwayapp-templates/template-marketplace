# Deploy LangBot - self-hosted Coze and Botpress alternative on Railway

AI bots for Discord, Telegram, Slack and WeChat

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langbot-self-hosted-coze-and-botpress-al)

## About

[LangBot](https://langbot.app) puts AI agents into the chat apps people already use: Discord, Telegram, Slack, LINE, WeChat, QQ, Lark, DingTalk and more. Connect any model (OpenAI, Claude, Gemini, DeepSeek, Ollama) or an agent you built in Dify, Coze or n8n, and manage every bot from one web dashboard.

This template runs the **latest LangBot release** on your own [Railway](https://railway.com) project with the full production stack: the LangBot core, the plugin runtime, PostgreSQL with pgvector for the knowledge base, and the HTML renderer. No config is required. Deploy, open the URL and create your admin account.

**Railway plan:** you need the Hobby plan or higher. The Free plan gives each service 0.5 GB of RAM, and the renderer needs about 0.6 GB.

The one-container LangBot setup keeps everything in SQLite and runs plugins in the same process. That is fine on a laptop, but on a server you want a real database, plugins that can crash without taking your bots down, and rich replies that render cleanly.

This template splits LangBot the way the official Docker Compose file does. Plugins run in their own service and talk to the core over Railway's private network with a shared token. PostgreSQL stores bots, history and knowledge base vectors (pgvector). The renderer turns long answers, tables and code into images for chat apps that can't show markdown. All secrets are generated for each deploy, and only the dashboard gets a public domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Renderer | `rockchin/langbot-renderer:latest` | Worker |
| Postgres | `pgvector/pgvector:pg18` | Database |
| Plugins | `rockchin/langbot:latest` | Database |
| LangBot | `rockchin/langbot:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Renderer | 8080 | Renderer port. Private only. |
| `RENDERER_TOKEN` | Renderer | (secret) | Bearer token for render requests. Generated for each deploy. |
| `RENDERER_CONCURRENCY` | Renderer | 3 | How many pages the renderer draws at the same time. |
| `POSTGRES_DB` | Postgres | langbot | Database name. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. Generated for each deploy. |
| `TZ` | Plugins | UTC | Time zone for plugin logs. |
| `PORT` | Plugins | 5400 | Control port of the plugin runtime. Private only. |
| `LANGBOT_PLUGIN_RUNTIME_CONTROL_TOKEN` | Plugins | (secret) | Token that the core must send to control the plugin runtime. Generated for each deploy. |
| `TZ` | LangBot | UTC | Time zone for logs and scheduled tasks, for example Europe/Berlin. |
| `PORT` | LangBot | 5300 | Port of the dashboard and API. The public domain points here. |
| `RENDER__URL` | LangBot | - | Renderer address for image replies (tables, code, long answers). |
| `BOX__ENABLED` | LangBot | false | Box code sandbox. Off, because it needs the Docker socket. |
| `DATABASE__USE` | LangBot | postgresql | Database engine. Keep postgresql. |
| `RENDER__TOKEN` | LangBot | (secret) | Token the core sends to the renderer. |
| `API__WEBHOOK_PREFIX` | LangBot | - | Base URL that chat platforms call for webhooks. Change it if you add a custom domain. |
| `MCP__STDIO__ENABLED` | LangBot | false | Local stdio MCP servers. Off on a shared host. Remote MCP servers still work. |
| `SYSTEM__JWT__SECRET` | LangBot | (secret) | Signs dashboard login sessions. Generated for each deploy. |
| `PLUGIN__RUNTIME_WS_URL` | LangBot | - | Where the core reaches the plugin runtime over the private network. |
| `DATABASE__POSTGRESQL__URL` | LangBot | - | Connection to the Postgres service over the private network. |
| `LANGBOT_PLUGIN_RUNTIME_CONTROL_TOKEN` | LangBot | (secret) | Shared token between the core and the plugin runtime. |

## Configuration

- **Healthcheck:** `/healthz`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `uv run --no-sync -m langbot_plugin.cli.__init__ rt`
- **Volume:** `/app/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/langbot-self-hosted-coze-and-botpress-al)
