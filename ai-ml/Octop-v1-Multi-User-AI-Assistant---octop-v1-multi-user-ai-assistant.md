# Deploy Octop v1 Multi-User AI Assistant on Railway

Self-hosted multi-agent AI assistant for teams, with chat apps and tools.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/octop-v1-multi-user-ai-assistant)

## About

Run Octop, the open-source multi-user AI assistant from Tencent Cloud, for your team on Railway. Each person gets their own experts (agents) with tools, memory, knowledge bases and schedules, reachable from a web dashboard and from Feishu, DingTalk, WeCom, QQ, WeChat, Telegram or Discord.

Octop is a single Python process: web dashboard, REST and WebSocket API, agent runtime with shell, file and browser tools, chat-app bridges, cron and connectors (OAuth and MCP). Hosting it well needs an always-on machine, a database for users, experts, channels and encrypted keys, durable storage for workspaces and knowledge bases, and a login from the first second. This community template runs the `ghcr.io/tencentcloud/octop:1.0.3b1` image (pinned by digest) with PostgreSQL as the control plane and agent memory, a volume for files, an admin created from generated credentials before the port opens, and tool approval switched on.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Octop | [baranberkay96/octop-railway](https://github.com/baranberkay96/octop-railway) (branch: main) (root: /services/octop) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Octop | 8088 | Port of the Octop dashboard and API. Railway's healthcheck and the public domain use it; keep 8088 unless you also change the domain's target port. |
| `OCTOP_LOG_LEVEL` | Octop | info | Octop log level: debug, info, warning or error. |
| `OCTOP_ADMIN_LOCALE` | Octop | en | Language of the first admin's dashboard and default experts: en or zh (first boot only; each user can change it later). |
| `OCTOP_DATABASE_URL` | Octop | - | PostgreSQL control-plane database (users, experts, channels, cron, settings, encrypted keys) and agent memory. Empty = SQLite on the volume. |
| `OCTOP_ENABLE_MOBILE` | Octop | false | Remote Android (redroid) needs Docker and kernel binder support, which Railway does not offer; kept off. |
| `OCTOP_LOG_TO_STDOUT` | Octop | true | true = forward Octop's application log (agents, channels, cron) from /data/.octop/logs to Railway's log view. |
| `OCTOP_ADMIN_PASSWORD` | Octop | (secret) | Admin password (min. 12 characters with letters and digits), generated at deploy. Change it here and redeploy to reset it; a password changed in the dashboard is kept until then. |
| `OCTOP_ADMIN_USERNAME` | Octop | (secret) | Login name of the first admin, created before the dashboard opens. Random on purpose: five wrong passwords lock a username for 15 minutes. |
| `OCTOP_DEFAULT_TIMEZONE` | Octop | UTC | IANA timezone for dashboard times and cron schedules, e.g. Europe/Istanbul (upstream default is Asia/Shanghai). |
| `OCTOP_SECURITY_DEFAULTS` | Octop | strict | strict = on the first boot, store a policy with tool approval on and the shell guard set to require approval. upstream = keep upstream defaults (approval off, guard warns only). |
| `OCTOP_ADMIN_DISPLAY_NAME` | Octop | Admin | Display name of the first admin (first boot only). |
| `POSTGRES_DB` | Postgres | railway | Default database created when the image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to the Postgres database over the private network. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to the Postgres DB. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to the DB (generated). |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Tags:** octop, ai-agent, multi-agent, team-assistant, feishu · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/octop-v1-multi-user-ai-assistant)
