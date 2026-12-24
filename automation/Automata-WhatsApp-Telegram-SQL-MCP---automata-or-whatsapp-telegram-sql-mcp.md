# Deploy Automata | WhatsApp, Telegram, SQL MCP on Railway

WhatsApp, Telegram & Postgres MCP for Claude | Alt to Zapier, Composio

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/automata-or-whatsapp-telegram-sql-mcp)

## About

Automata connects Claude, ChatGPT, Codex, Cursor and other AI assistants to your WhatsApp, Telegram, email and PostgreSQL. Link an account by QR code, add a mailbox or paste a database URL, then choose which chats, folders, tables and tools each assistant can use. Teams share connections with roles, invitations and email alerts when a connection drops.

Five services, one shared Postgres:

- **Automata MCP**: dashboard and `/mcp` endpoint.
- **WhatsApp Bridge** + **Redis**: WhatsApp.
- **Telegram Bridge**: Telegram.
- **Postgres**: all data, each service in its own schema.

Secrets are generated at deploy. WhatsApp, email and SQL work out of the box; Telegram needs API keys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Automata MCP | `ghcr.io/ju-li/automata-mcp-web:latest` | Web service |
| Redis | `redis:8.2` | Database |
| Telegram Bridge | `ghcr.io/ju-li/automata-mcp-telegram-bridge:latest` | Worker |
| WhatsApp Bridge | `ghcr.io/operational-intelligence-inc/automata-whatsapp-server:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `NUXT_SMTP_TLS` | Automata MCP | false | false uses STARTTLS when offered (port 587); set true for implicit TLS (port 465) |
| `NUXT_MAIL_FROM` | Automata MCP | - | From address for alert and invitation emails. Must be one your SMTP provider accepts |
| `NUXT_SMTP_HOST` | Automata MCP | - | SMTP server hostname. Optional: leave empty and no email is sent (invitation links are still shown to copy) |
| `NUXT_SMTP_PORT` | Automata MCP | 587 | SMTP server port, usually 587 (STARTTLS) or 465 (TLS) |
| `NUXT_WEBHOOK_URL` | Automata MCP | - | Where the WhatsApp Bridge posts connection events, so disconnect alerts go out in seconds. Keep the path as is |
| `NUXT_DATABASE_URL` | Automata MCP | - | Postgres connection URL for the app's own data (users, organizations, connections, tokens). Required; migrated at boot |
| `NUXT_TELEGRAM_URL` | Automata MCP | - | Private URL of the Telegram Bridge |
| `NUXT_EVOLUTION_URL` | Automata MCP | - | Private URL of the WhatsApp Bridge |
| `NUXT_SMTP_PASSWORD` | Automata MCP | (secret) | SMTP password or API key |
| `NUXT_SMTP_USERNAME` | Automata MCP | (secret) | SMTP user name |
| `NUXT_MAIL_FROM_NAME` | Automata MCP | Automata MCP | Sender name shown on outgoing emails |
| `NUXT_PUBLIC_APP_URL` | Automata MCP | - | Public URL of this app, used for connector URLs, AI sign-in and email links. Set to your custom domain if you add one |
| `NUXT_WEBHOOK_SECRET` | Automata MCP | (secret) | Shared secret both bridges send with each webhook, generated at deploy. Keep it secret |
| `NUXT_TELEGRAM_ADMIN_KEY` | Automata MCP | - | Telegram Bridge admin key, used only to create and delete Telegram sessions |
| `NUXT_EVOLUTION_ADMIN_KEY` | Automata MCP | - | WhatsApp Bridge admin key, used only to create and delete WhatsApp connections |
| `NUXT_ENCRYPTION_MASTER_KEY` | Automata MCP | - | Encrypts synced email at rest, generated at deploy. Keep it secret and back it up outside Railway. Change it only by following docs/encryption.md |
| `NUXT_TELEGRAM_DATABASE_URL` | Automata MCP | - | Postgres connection URL for reading synced Telegram chats (telegram schema). Opened read-only |
| `NUXT_EVOLUTION_DATABASE_URL` | Automata MCP | - | Postgres connection URL for reading WhatsApp messages (public schema). Opened read-only |
| `REDISHOST` | Redis | - | Private hostname of the Redis service, only reachable from other services in this project |
| `REDISPORT` | Redis | 6379 | Port Redis listens on |
| `REDISUSER` | Redis | default | Redis user name |
| `REDIS_URL` | Redis | - | Full private-network connection URL for Redis |
| `REDISPASSWORD` | Redis | (secret) | Same value as REDIS_PASSWORD, under the name some clients expect |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated at deploy. Keep it secret |
| `TELEGRAM_API_ID` | Telegram Bridge | - | Telegram API ID from my.telegram.org. Optional: leave both API fields empty to run without Telegram (WhatsApp and SQL still work). Set both or neither |
| `TELEGRAM_API_HASH` | Telegram Bridge | - | Telegram API hash from my.telegram.org (32 hex characters). Set together with TELEGRAM_API_ID, or leave both empty |
| `TELEGRAM_BRIDGE_PORT` | Telegram Bridge | 8095 | Port the bridge listens on. Fixed here because Railway injects PORT=8080; the app connects on 8095 |
| `TELEGRAM_BRIDGE_ADMIN_KEY` | Telegram Bridge | - | Admin key the app uses only to create and delete Telegram sessions, generated at deploy. Keep it secret |
| `TELEGRAM_BRIDGE_DATABASE_URL` | Telegram Bridge | - | Postgres connection URL. The bridge stores sessions and synced chats in its own telegram schema |
| `TELEGRAM_SESSION_ENCRYPTION_KEY` | Telegram Bridge | - | Encrypts stored Telegram sessions, generated at deploy. Never change or lose it: doing so unlinks every Telegram account |
| `SERVER_URL` | WhatsApp Bridge | - | Public URL of the WhatsApp Bridge, used in links it generates |
| `SERVER_PORT` | WhatsApp Bridge | 8080 | Port the bridge listens on. Fixed because it reads SERVER_PORT, not Railway's PORT; Automata MCP connects on 8080 |
| `DEL_INSTANCE` | WhatsApp Bridge | false | Never deletes a WhatsApp connection by itself; Automata decides |
| `QRCODE_LIMIT` | WhatsApp Bridge | 30 | QR codes shown before an unscanned pairing stops. Opening the pairing screen starts a new count |
| `CACHE_REDIS_URI` | WhatsApp Bridge | - | Redis connection URL for the bridge's cache, on the private network |
| `DATABASE_PROVIDER` | WhatsApp Bridge | postgresql | Database engine the bridge stores sessions, chats and messages in |
| `TELEMETRY_ENABLED` | WhatsApp Bridge | false | Turns off anonymous usage telemetry |
| `CACHE_LOCAL_ENABLED` | WhatsApp Bridge | false | Turns off the in-memory cache; Redis is used instead |
| `CACHE_REDIS_ENABLED` | WhatsApp Bridge | true | Uses Redis as the bridge's cache |
| `AUTHENTICATION_API_KEY` | WhatsApp Bridge | (secret) | Admin key for the bridge, generated at deploy. Automata MCP uses it only to create and delete WhatsApp connections. Keep it secret |
| `CACHE_REDIS_PREFIX_KEY` | WhatsApp Bridge | evolution | Prefix for the bridge's keys in Redis |
| `WEBHOOK_GLOBAL_ENABLED` | WhatsApp Bridge | false | Keep false. Automata registers a webhook per connection; enabling the global one delivers every event twice |
| `DATABASE_CONNECTION_URI` | WhatsApp Bridge | - | Postgres connection URL. The bridge writes to the public schema of the shared database |
| `DATABASE_SAVE_DATA_CHATS` | WhatsApp Bridge | true | Stores chats, used for the chat list and token scoping |
| `DATABASE_SAVE_DATA_CONTACTS` | WhatsApp Bridge | true | Stores contacts, used to show names instead of phone numbers |
| `DATABASE_SAVE_DATA_HISTORIC` | WhatsApp Bridge | true | Imports past conversations when a number is linked. Must be true before the QR code is scanned |
| `DATABASE_SAVE_DATA_INSTANCE` | WhatsApp Bridge | true | Stores WhatsApp connection records |
| `DATABASE_SAVE_IS_ON_WHATSAPP` | WhatsApp Bridge | true | Caches which numbers are on WhatsApp, saving a lookup on each send and linking a contact's private ID to their phone number once seen. Keep true |
| `DATABASE_SAVE_MESSAGE_UPDATE` | WhatsApp Bridge | true | Stores message status updates such as delivered and read |
| `DATABASE_SAVE_DATA_NEW_MESSAGE` | WhatsApp Bridge | true | Stores incoming and outgoing messages so your AI can read and search them |
| `DATABASE_SAVE_IS_ON_WHATSAPP_DAYS` | WhatsApp Bridge | 7 | Days a cached number is kept. Older entries are never read and are deleted hourly. Bounds how long other people's phone numbers are stored |
| `AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES` | WhatsApp Bridge | true | Lets Automata MCP read each connection's own key when it creates one |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/evolution/instances`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/automata-or-whatsapp-telegram-sql-mcp)
