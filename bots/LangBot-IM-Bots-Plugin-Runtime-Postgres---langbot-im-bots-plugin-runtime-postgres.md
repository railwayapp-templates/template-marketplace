# Deploy LangBot IM Bots + Plugin Runtime (Postgres) on Railway

LangBot for Telegram, Discord, Slack with Postgres. Not for the Free plan.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langbot-im-bots-plugin-runtime-postgres)

## About

LangBot is an open source platform for running AI bots on instant messaging apps. Connect Telegram, Discord, Slack, Lark, DingTalk, WeCom, QQ, WeChat Official Accounts or LINE to models such as OpenAI, Anthropic, DeepSeek, Gemini, Ollama, Dify or n8n, and manage bots, pipelines, knowledge bases and plugins from one web UI.

This template runs the official upstream layout: the LangBot core (web UI, API, webhooks and IM adapters) and a separate Plugin Runtime that executes plugins, both from the pinned `rockchin/langbot:v4.11.4` image. Data lives in a pgvector Postgres service instead of SQLite, and the runtime is reachable only over Railway's private network with a generated control token. The owner account is created automatically on first boot from the email you enter, so nobody else can claim your instance before you sign in.

**Plan requirement:** LangBot does not start on the Railway Free plan, which caps each service at 0.5 GB of RAM. It started with a 1 GB limit in our tests. Use the Hobby plan or higher for regular use.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector:pg17` | Database |
| LangBot | `rockchin/langbot:v4.11.4` | Web service |
| Plugin Runtime | `rockchin/langbot:v4.11.4` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | langbot | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (IPv6, includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser (LangBot migrations run CREATE EXTENSION vector, which needs it). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |
| `DATABASE_PRIVATE_URL` | Postgres | - | Private-network connection string (same as DATABASE_URL). |
| `TZ` | LangBot | UTC | Container time zone (upstream compose uses Asia/Shanghai). |
| `PORT` | LangBot | 5300 | LangBot web UI, API and webhook listen port (api.port in config.yaml). Railway's healthcheck probes $PORT, so keep it equal to 5300. |
| `BOX__ENABLED` | LangBot | false | Box sandbox runtime (box.enabled). Off on Railway: Box needs the host Docker socket or nsjail namespaces. Shell/file agent tools and stdio MCP servers are unavailable; skills, HTTP/SSE MCP servers and plugins still work. |
| `DATABASE__USE` | LangBot | postgresql | Database backend (database.use). postgresql stores bots, pipelines, models, plugins and history in the Postgres service instead of SQLite on the volume. |
| `API__WEBHOOK_PREFIX` | LangBot | - | Public base URL used to build webhook callback URLs shown in the bot settings (api.webhook_prefix). Update it if you add a custom domain. |
| `LANGBOT_ADMIN_EMAIL` | LangBot | - | Email for the LangBot owner account, created automatically on first boot. Required: LangBot otherwise lets the first visitor of the URL become the owner. |
| `MCP__STDIO__ENABLED` | LangBot | false | Local stdio MCP servers (mcp.stdio.enabled). Off because they run arbitrary commands (GHSA-3pvh-63gf-j9mw) and need Box. Use streamable HTTP or SSE MCP servers instead. |
| `SYSTEM__JWT__SECRET` | LangBot | (secret) | Signs web UI session tokens (system.jwt.secret). Rotating it signs everyone out. |
| `SYSTEM__RECOVERY_KEY` | LangBot | - | Instance recovery key for the Forgot password flow on the login page (system.recovery_key). Keep it private. |
| `LANGBOT_ADMIN_PASSWORD` | LangBot | (secret) | Initial password for the owner account (sign in with LANGBOT_ADMIN_EMAIL). Only used on first boot; change it in the web UI afterwards. |
| `PLUGIN__RUNTIME_WS_URL` | LangBot | - | Control WebSocket of the Plugin Runtime service over private networking (plugin.runtime_ws_url). Must include port 5400. |
| `SPACE__DISABLE_TELEMETRY` | LangBot | false | Set to true to stop LangBot's optional usage and execution telemetry to LangBot Space (space.disable_telemetry). Upstream default is false. |
| `DATABASE__POSTGRESQL__URL` | LangBot | - | Postgres connection string (database.postgresql.url). LangBot switches postgresql:// to asyncpg itself; migrations run on boot and need the pgvector extension. |
| `LANGBOT_PLUGIN_RUNTIME_CONTROL_TOKEN` | LangBot | (secret) | Shared secret sent to the Plugin Runtime in the WebSocket handshake. Must match the Plugin Runtime value. |
| `TZ` | Plugin Runtime | UTC | Container time zone. |
| `PORT` | Plugin Runtime | 5400 | Control WebSocket port (rt --ws-control-port default). It also serves the unauthenticated GET /healthz that Railway probes. |
| `LANGBOT_PLUGIN_RUNTIME_CONTROL_TOKEN` | Plugin Runtime | (secret) | Shared secret LangBot must present to open the control WebSocket (at least 32 characters). LangBot reads it by reference. |

## Configuration

- **Start command:** `docker-entrypoint.sh postgres -c "listen_addresses=*"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'echo aW1wb3J0IGpzb24KaW1wb3J0IG9zCmltcG9ydCBzeXMKaW1wb3J0IHRpbWUKaW1wb3J0IHVybGxpYi5yZXF1ZXN0CgpUQUcgPSAiW3NlZWQtYWRtaW5dIgplbWFpbCA9IG9zLmVudmlyb24uZ2V0KCJMQU5HQk9UX0FETUlOX0VNQUlMIiwgIiIpLnN0cmlwKCkKcGFzc3dvcmQgPSBvcy5lbnZpcm9uLmdldCgiTEFOR0JPVF9BRE1JTl9QQVNTV09SRCIsICIiKQp1cmwgPSAiaHR0cDovLzEyNy4wLjAuMTolcy9hcGkvdjEvdXNlci9pbml0IiAlIG9zLmVudmlyb24uZ2V0KCJBUElfX1BPUlQiLCAiNTMwMCIpCgppZiBub3QgZW1haWwgb3Igbm90IHBhc3N3b3JkOgogICAgcHJpbnQoVEFHLCAiV0FSTklORzogTEFOR0JPVF9BRE1JTl9FTUFJTCBvciBMQU5HQk9UX0FETUlOX1BBU1NXT1JEIGlzIGVtcHR5OyB0aGUgZmlyc3QgdmlzaXRvciBjYW4gY2xhaW0gdGhpcyBpbnN0YW5jZSIsIGZsdXNoPVRydWUpCiAgICBzeXMuZXhpdCgwKQoKZGVhZGxpbmUgPSB0aW1lLnRpbWUoKSArIDkwMAp3aGlsZSB0aW1lLnRpbWUoKSA8IGRlYWRsaW5lOgogICAgdHJ5OgogICAgICAgIHdpdGggdXJsbGliLnJlcXVlc3QudXJsb3Blbih1cmwsIHRpbWVvdXQ9MykgYXMgcjoKICAgICAgICAgICAgc3RhdGUgPSBqc29uLmxvYWQocikKICAgICAgICBpZiAoc3RhdGUuZ2V0KCJkYXRhIikgb3Ige30pLmdldCgiaW5pdGlhbGl6ZWQiKToKICAgICAgICAgICAgcHJpbnQoVEFHLCAib3duZXIgYWNjb3VudCBhbHJlYWR5IGV4aXN0czsgbm90aGluZyB0byBkbyIsIGZsdXNoPVRydWUpCiAgICAgICAgICAgIHN5cy5leGl0KDApCiAgICAgICAgYm9keSA9IGpzb24uZHVtcHMoeyJ1c2VyIjogZW1haWwsICJwYXNzd29yZCI6IHBhc3N3b3JkfSkuZW5jb2RlKCkKICAgICAgICByZXEgPSB1cmxsaWIucmVxdWVzdC5SZXF1ZXN0KHVybCwgZGF0YT1ib2R5LCBtZXRob2Q9IlBPU1QiLCBoZWFkZXJzPXsiQ29udGVudC1UeXBlIjogImFwcGxpY2F0aW9uL2pzb24ifSkKICAgICAgICB3aXRoIHVybGxpYi5yZXF1ZXN0LnVybG9wZW4ocmVxLCB0aW1lb3V0PTYwKSBhcyByOgogICAgICAgICAgICByZXMgPSBqc29uLmxvYWQocikKICAgICAgICBpZiByZXMuZ2V0KCJjb2RlIikgPT0gMDoKICAgICAgICAgICAgcHJpbnQoVEFHLCAiY3JlYXRlZCBvd25lciBhY2NvdW50IiwgZW1haWwsIGZsdXNoPVRydWUpCiAgICAgICAgZWxzZToKICAgICAgICAgICAgcHJpbnQoVEFHLCAiaW5pdCByZWZ1c2VkOiBjb2RlPSVzIG1zZz0lcyIgJSAocmVzLmdldCgiY29kZSIpLCByZXMuZ2V0KCJtc2ciKSksIGZsdXNoPVRydWUpCiAgICAgICAgc3lzLmV4aXQoMCkKICAgIGV4Y2VwdCBFeGNlcHRpb246CiAgICAgICAgdGltZS5zbGVlcCgwLjUpCnByaW50KFRBRywgIkVSUk9SOiBMYW5nQm90IEFQSSBkaWQgbm90IGFuc3dlciBvbiBsb29wYmFjayB3aXRoaW4gMTUgbWludXRlcyIsIGZsdXNoPVRydWUpCnN5cy5leGl0KDEpCg== | base64 -d > /tmp/seed-admin.py; python /tmp/seed-admin.py & exec uv run --no-sync main.py'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Start command:** `uv run --no-sync -m langbot_plugin.cli.__init__ rt`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/langbot-im-bots-plugin-runtime-postgres)
