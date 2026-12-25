# Deploy WAHA + Chatwoot on Railway

Answer WhatsApp chats as a team: WAHA and Chatwoot, ready to connect.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/waha-chatwoot)

## About

![Chatwoot logo](https://github.com/chatwoot.png)

This template turns one WhatsApp number into a shared inbox for your whole team. **Chatwoot** is the open source support desk where agents read, assign and answer chats. **WAHA** is the WhatsApp HTTP API that links your number by QR code. WAHA has a built-in Chatwoot app, so no extra workflow tool sits between them. Both run in one Railway project with PostgreSQL, Redis and file storage. The versions are pinned: Chatwoot v4.21.0 Community Edition and WAHA 2026.11.1. Expect roughly $15 to $25 a month on Railway for light use (approximate), with no fee per agent or per message.

---

**One number, many agents.** Everyone answers from the same inbox, with assignment, labels, private notes and canned replies.

**Replies from the phone are kept.** Messages sent from the linked phone also appear in Chatwoot, as private notes by default, so the history stays complete.

**Your data stays with you.** Chats, contacts and files live in your own database and bucket.

**Sessions survive restarts.** The WhatsApp login is kept on a volume, so a redeploy does not ask for a new QR scan.

**More channels later.** Chatwoot can also take website chat, email and other channels in the same place.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Chatwoot | `chatwoot/chatwoot:v4.21.0-ce` | Web service |
| Chatwoot Worker | `chatwoot/chatwoot:v4.21.0-ce` | Worker |
| Postgres | `pgvector/pgvector:0.8.7-pg17` | Database |
| Redis | `redis:8.2.13-alpine` | Database |
| WAHA | `devlikeapro/waha:gows-2026.11.1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Chatwoot | 3000 | Port the Chatwoot web server listens on. |
| `NODE_ENV` | Chatwoot | production | Serves the production web assets. |
| `FORCE_SSL` | Chatwoot | false | Railway already serves HTTPS. Keep false so the health check works. |
| `LOG_LEVEL` | Chatwoot | info | How much detail to log: debug, info, warn or error. |
| `RAILS_ENV` | Chatwoot | production | Runs Chatwoot in production mode. |
| `REDIS_URL` | Chatwoot | - | Redis address for cache and background jobs. Chatwoot uses database 0. |
| `FRONTEND_URL` | Chatwoot | - | Public address of Chatwoot. Change it if you add a custom domain. |
| `POSTGRES_HOST` | Chatwoot | - | Private address of the Postgres service. |
| `POSTGRES_PORT` | Chatwoot | 5432 | PostgreSQL port. |
| `DEFAULT_LOCALE` | Chatwoot | en | Default language, such as en, es or pt_BR. |
| `REDIS_PASSWORD` | Chatwoot | (secret) | Redis password. Copied from the Redis service. |
| `STORAGE_REGION` | Chatwoot | - | Region of the storage bucket. Filled in from the Files bucket. |
| `SECRET_KEY_BASE` | Chatwoot | (secret) | Signs login sessions. Generated for you; keep it unchanged. |
| `INSTALLATION_ENV` | Chatwoot | docker | Tells Chatwoot it runs from the Docker image. |
| `STORAGE_ENDPOINT` | Chatwoot | - | Address of the storage bucket. Filled in from the Files bucket. |
| `POSTGRES_DATABASE` | Chatwoot | chatwoot | Database name for Chatwoot. |
| `POSTGRES_PASSWORD` | Chatwoot | (secret) | PostgreSQL password. Copied from the Postgres service. |
| `POSTGRES_USERNAME` | Chatwoot | (secret) | PostgreSQL user. Copied from the Postgres service. |
| `RACK_ATTACK_LIMIT` | Chatwoot | 30000 | Requests allowed per minute from one address. Raised so WAHA is not blocked. |
| `RAILS_LOG_TO_STDOUT` | Chatwoot | true | Sends logs to Railway. |
| `STORAGE_BUCKET_NAME` | Chatwoot | - | Name of the storage bucket. Filled in from the Files bucket. |
| `ENABLE_ACCOUNT_SIGNUP` | Chatwoot | false | false keeps public sign-up closed. You create the first account on first visit. |
| `STORAGE_ACCESS_KEY_ID` | Chatwoot | - | Access key ID for the storage bucket. Filled in from the Files bucket. |
| `ACTIVE_STORAGE_SERVICE` | Chatwoot | s3_compatible | Where attachments are kept. s3_compatible uses the Railway bucket named Files. |
| `STORAGE_FORCE_PATH_STYLE` | Chatwoot | false | Railway buckets use host-style addresses. Keep false. |
| `STORAGE_SECRET_ACCESS_KEY` | Chatwoot | (secret) | Secret access key for the storage bucket. Filled in from the Files bucket. |
| `RACK_TIMEOUT_SERVICE_TIMEOUT` | Chatwoot | 60 | Seconds before a slow request is stopped. WAHA recommends 60. |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | Chatwoot | - | Encrypts sensitive fields such as two-factor secrets. Generated for you; keep it unchanged. |
| `CONVERSATION_MESSAGE_PER_MINUTE_LIMIT` | Chatwoot | 3000 | Messages allowed per minute in a conversation. Raised so history import works. |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | Chatwoot | - | Second encryption key, for searchable fields. Generated for you; keep it unchanged. |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | Chatwoot | - | Salt for the encryption keys. Generated for you; keep it unchanged. |
| `NODE_ENV` | Chatwoot Worker | - | Serves the production web assets. Copied from the Chatwoot service. |
| `FORCE_SSL` | Chatwoot Worker | - | Railway already serves HTTPS. Copied from the Chatwoot service. |
| `LOG_LEVEL` | Chatwoot Worker | - | How much detail to log: debug, info, warn or error. Copied from the Chatwoot service. |
| `RAILS_ENV` | Chatwoot Worker | - | Runs Chatwoot in production mode. Copied from the Chatwoot service. |
| `REDIS_URL` | Chatwoot Worker | - | Redis address for cache and background jobs. Copied from the Chatwoot service. |
| `FRONTEND_URL` | Chatwoot Worker | - | Public address of Chatwoot. Copied from the Chatwoot service. |
| `POSTGRES_HOST` | Chatwoot Worker | - | Private address of the Postgres service. Copied from the Chatwoot service. |
| `POSTGRES_PORT` | Chatwoot Worker | - | PostgreSQL port. Copied from the Chatwoot service. |
| `DEFAULT_LOCALE` | Chatwoot Worker | - | Default language, such as en, es or pt_BR. Copied from the Chatwoot service. |
| `REDIS_PASSWORD` | Chatwoot Worker | (secret) | Redis password. Copied from the Chatwoot service. |
| `STORAGE_REGION` | Chatwoot Worker | - | Region of the storage bucket. Copied from the Chatwoot service. |
| `SECRET_KEY_BASE` | Chatwoot Worker | (secret) | Signs login sessions. Copied from the Chatwoot service. |
| `INSTALLATION_ENV` | Chatwoot Worker | - | Tells Chatwoot it runs from the Docker image. Copied from the Chatwoot service. |
| `STORAGE_ENDPOINT` | Chatwoot Worker | - | Address of the storage bucket. Copied from the Chatwoot service. |
| `POSTGRES_DATABASE` | Chatwoot Worker | - | Database name for Chatwoot. Copied from the Chatwoot service. |
| `POSTGRES_PASSWORD` | Chatwoot Worker | (secret) | PostgreSQL password. Copied from the Chatwoot service. |
| `POSTGRES_USERNAME` | Chatwoot Worker | (secret) | PostgreSQL user. Copied from the Chatwoot service. |
| `RACK_ATTACK_LIMIT` | Chatwoot Worker | - | Requests allowed per minute from one address. Copied from the Chatwoot service. |
| `RAILS_LOG_TO_STDOUT` | Chatwoot Worker | - | Sends logs to Railway. Copied from the Chatwoot service. |
| `STORAGE_BUCKET_NAME` | Chatwoot Worker | - | Name of the storage bucket. Copied from the Chatwoot service. |
| `ENABLE_ACCOUNT_SIGNUP` | Chatwoot Worker | - | false keeps public sign-up closed. Copied from the Chatwoot service. |
| `STORAGE_ACCESS_KEY_ID` | Chatwoot Worker | - | Access key ID for the storage bucket. Copied from the Chatwoot service. |
| `ACTIVE_STORAGE_SERVICE` | Chatwoot Worker | - | Where attachments are kept. Copied from the Chatwoot service. |
| `STORAGE_FORCE_PATH_STYLE` | Chatwoot Worker | - | Railway buckets use host-style addresses. Copied from the Chatwoot service. |
| `STORAGE_SECRET_ACCESS_KEY` | Chatwoot Worker | (secret) | Secret access key for the storage bucket. Copied from the Chatwoot service. |
| `RACK_TIMEOUT_SERVICE_TIMEOUT` | Chatwoot Worker | - | Seconds before a slow request is stopped. Copied from the Chatwoot service. |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | Chatwoot Worker | - | Encrypts sensitive fields such as two-factor secrets. Copied from the Chatwoot service. |
| `CONVERSATION_MESSAGE_PER_MINUTE_LIMIT` | Chatwoot Worker | - | Messages allowed per minute in a conversation. Copied from the Chatwoot service. |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | Chatwoot Worker | - | Second encryption key, for searchable fields. Copied from the Chatwoot service. |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | Chatwoot Worker | - | Salt for the encryption keys. Copied from the Chatwoot service. |
| `POSTGRES_DB` | Postgres | chatwoot | Database created for Chatwoot on first start. |
| `POSTGRES_USER` | Postgres | (secret) | PostgreSQL admin user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | PostgreSQL password. Generated for you at deploy. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. Generated for you at deploy. |
| `PORT` | WAHA | 3000 | Port the WAHA API and dashboard listen on. |
| `REDIS_URL` | WAHA | - | Redis address for the message queue. WAHA uses database 1. |
| `CHATWOOT_URL` | WAHA | - | Private address of Chatwoot. Type this address into the ChatWoot URL field in WAHA. |
| `WAHA_API_KEY` | WAHA | (secret) | Key for the WAHA API and dashboard. Generated for you. |
| `WAHA_APPS_ON` | WAHA | chatwoot | Apps to switch on. |
| `WAHA_BASE_URL` | WAHA | - | Public address of WAHA. Chatwoot sends replies here, so it must be public. |
| `WAHA_PRINT_QR` | WAHA | False | Keeps QR codes out of the logs. Use the dashboard instead. |
| `WAHA_LOG_LEVEL` | WAHA | info | How much detail to log: error, warn, info, debug or trace. |
| `WAHA_PUBLIC_URL` | WAHA | - | Public address used in dashboard links. Change it if you add a custom domain. |
| `WAHA_APPS_ENABLED` | WAHA | True | Turns on WAHA apps, which the Chatwoot link needs. |
| `WAHA_API_KEY_PLAIN` | WAHA | (secret) | Same key in plain form. The Chatwoot app needs it. |
| `WAHA_MEDIA_STORAGE` | WAHA | LOCAL | Keeps received files on the volume while they go to Chatwoot. |
| `WHATSAPP_FILES_FOLDER` | WAHA | /data/.media | Folder on the volume for received files. |
| `WAHA_DASHBOARD_ENABLED` | WAHA | True | Turns on the dashboard at /dashboard. |
| `WHATSAPP_START_SESSION` | WAHA | default | Session created at start. Link your phone to it in the dashboard. |
| `WAHA_DASHBOARD_PASSWORD` | WAHA | (secret) | Password for the dashboard. Generated for you. |
| `WAHA_DASHBOARD_USERNAME` | WAHA | (secret) | User name for the dashboard. |
| `WHATSAPP_DEFAULT_ENGINE` | WAHA | GOWS | WhatsApp engine. GOWS runs without a browser and is the one this image is built for. |
| `WHATSAPP_SWAGGER_ENABLED` | WAHA | False | Turns the API documentation page on or off. |
| `WAHA_LOCAL_STORE_BASE_DIR` | WAHA | /data/.sessions | Folder on the volume that keeps the WhatsApp login. |
| `WAHA_RESTART_ALL_SESSIONS` | WAHA | True | Restarts linked sessions after a redeploy. |
| `WHATSAPP_SWAGGER_PASSWORD` | WAHA | (secret) | Password for the API documentation page. Generated for you. |
| `WHATSAPP_SWAGGER_USERNAME` | WAHA | (secret) | User name for the API documentation page, if you turn it on. |

## Configuration

- **Start command:** `/bin/sh -c "rm -f tmp/pids/server.pid && bundle exec rails db:chatwoot_prepare && exec bundle exec rails s -p 3000 -b ::"`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `bundle exec sidekiq -C config/sidekiq.yml`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "chown redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --maxmemory-policy noeviction --dir /data"`
- **Volume:** `/data`
- **Healthcheck:** `/ping`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/waha-chatwoot)
