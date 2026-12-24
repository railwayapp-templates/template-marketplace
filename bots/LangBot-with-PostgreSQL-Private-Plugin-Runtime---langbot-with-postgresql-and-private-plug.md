# Deploy LangBot with PostgreSQL & Private Plugin Runtime on Railway

LangBot Railway template for Telegram and Discord with auto admin setup

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langbot-with-postgresql-and-private-plug)

## About

This LangBot Railway template lets you self-host AI chatbots for Telegram, Discord, Slack and other messaging platforms. Enter your email to deploy LangBot v4.12.4 with automatic admin setup, PostgreSQL 17 and a private plugin runtime. Only the dashboard and webhook service has a public HTTPS address.

### How do I deploy LangBot on Railway?

1. Click **Deploy** and enter your email in **LANGBOT_ADMIN_EMAIL** under Core. This is the only required input.
2. Wait for Core, Runtime and Postgres to start. On a fresh database, Core creates the first workspace owner before it serves web requests.
3. Open **Core → Variables** in Railway and reveal **LANGBOT_ADMIN_PASSWORD**. No password is sent by email.
4. Open the Core domain, sign in with that email and generated password, then change the password in LangBot.
5. Add your model provider, configure a bot adapter and connect it to a pipeline. Use the public Core URL for HTTPS callbacks. If you add a custom domain, update **API__WEBHOOK_PREFIX**.

### Will a redeploy reset my admin password?

No. Once the account exists, LangBot keeps the credentials stored in PostgreSQL. Changing either bootstrap variable will not reset your login. In a fresh Railway installation, we changed the password, redeployed Core and Runtime, and verified that the same owner could sign in with the new password. The original password and a second initialization attempt were rejected.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres@sha256:84962f84a57fd2e6333de040999ad81cb6497e10bbf428579955fec06c5db325` | Database |
| Runtime | `rockchin/langbot@sha256:f96d63abe9b9c35cc72fb1fdf7e3da1c7c6db2dae950609238a8fde08cfb6240` | Database |
| Core | `rockchin/langbot@sha256:f96d63abe9b9c35cc72fb1fdf7e3da1c7c6db2dae950609238a8fde08cfb6240` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | langbot | Initial application database. Keep this name unchanged after first boot. |
| `APP_PASSWORD` | Postgres | (secret) | Generated login password for the langbot role. Rotate in SQL before changing it here. |
| `POSTGRES_USER` | Postgres | (secret) | Local database administrator. Core uses a separate login. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated administrator password. Keep private to Postgres. |
| `PORT` | Runtime | 5400 | Internal control and health port. Keep private. |
| `LANGBOT_PLUGIN_RUNTIME_CONTROL_TOKEN` | Runtime | (secret) | Generated WebSocket credential shared with Core. Never add it to a URL. |
| `PORT` | Core | 5300 | Internal HTTP port for the dashboard, webhooks and health checks. |
| `VDB__USE` | Core | none | Use text-only retrieval. Configure a vector store before enabling semantic search. |
| `BOX__ENABLED` | Core | false | Keep sandbox execution off. No Docker socket or Box service is provided. |
| `DATABASE__USE` | Core | postgresql | Use the dedicated PostgreSQL service for accounts and durable application state. |
| `API__WEBHOOK_PREFIX` | Core | - | Public HTTPS origin for callbacks. Update when switching to a custom domain. |
| `LANGBOT_ADMIN_EMAIL` | Core | - | Email for the first workspace owner. Use your own address. No signup email is sent. |
| `MCP__STDIO__ENABLED` | Core | false | Disable local MCP command execution. |
| `SYSTEM__JWT__SECRET` | Core | (secret) | Generated signing secret. Keep stable to preserve login sessions. |
| `LANGBOT_ADMIN_PASSWORD` | Core | (secret) | Generated first-login password. Find it in Core Variables and change it in LangBot. Redeploys do not reset it. |
| `PLUGIN__RUNTIME_WS_URL` | Core | - | Private WebSocket endpoint for the separate plugin process. |
| `SPACE__DISABLE_TELEMETRY` | Core | true | Disable optional product usage reports. |
| `DATABASE__POSTGRESQL__URL` | Core | - | Private connection for migrations and application queries using the database owner role. |
| `SPACE__DISABLE_RELEASE_CHECK` | Core | true | Skip the optional release check on boot. |
| `PLUGIN__GITHUB_MIRROR__ENABLED` | Core | false | Download directly from GitHub without third-party mirrors. |
| `LANGBOT_PLUGIN_RUNTIME_CONTROL_TOKEN` | Core | (secret) | Authenticates Core to Runtime. Keep linked to the Runtime secret. |

## Configuration

- **Start command:** `/bin/sh -ec 'printf "CREATE ROLE langbot LOGIN PASSWORD \047%s\047; ALTER DATABASE langbot OWNER TO langbot;\n" "$APP_PASSWORD" > /docker-entrypoint-initdb.d/langbot.sql; exec docker-entrypoint.sh postgres'`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `uv run --no-sync -m langbot_plugin.cli.__init__ rt`
- **Healthcheck:** `/healthz`
- **Volume:** `/app/data`
- **Start command:** `uv run --no-sync python -c 'import os,langbot.__main__ as app; from langbot.pkg.utils import paths,tiktoken_cache; tiktoken_cache.ensure_offline_tiktoken_cache(paths.get_data_path("tiktoken_cache")); from langbot.pkg.api.http.controller.main import HTTPController as H; start=H.initialize; exec(chr(10).join(["async def init(self):"," u=self.ap.user_service"," if not await u.is_initialized():","  if not email or len(password)<24: raise ValueError()","  await u.create_user(email,password)"," await start(self)"])); email=os.environ.pop("LANGBOT_ADMIN_EMAIL","").strip(); password=os.environ.pop("LANGBOT_ADMIN_PASSWORD",""); H.initialize=init; app.main()' --standalone-runtime`
- **Networking:** Public domain with automatic HTTPS

**Category:** Bots

[View on Railway →](https://railway.com/deploy/langbot-with-postgresql-and-private-plug)
