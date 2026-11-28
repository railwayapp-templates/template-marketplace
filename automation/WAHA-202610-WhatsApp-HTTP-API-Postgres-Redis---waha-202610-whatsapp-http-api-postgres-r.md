# Deploy WAHA 2026.10 WhatsApp HTTP API (Postgres + Redis) on Railway

Self-hosted WhatsApp REST API with dashboard, Swagger and API-key auth.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/waha-202610-whatsapp-http-api-postgres-r)

## About

WAHA (WhatsApp HTTP API) is a self-hosted REST API for WhatsApp: link a number by QR code, then send and receive messages, media, groups, contacts and status updates over HTTP, with webhooks for incoming events. This template runs WAHA 2026.10.1 with Postgres session storage, Redis for its apps, the dashboard and Swagger UI, all behind generated credentials.

> This template runs WAHA by devlike.pro (Apache-2.0). It is a community template, not affiliated with devlike.pro, Meta or WhatsApp.

WAHA keeps a long-lived WhatsApp connection per session (one session = one phone number) and exposes it as an HTTP API with an OpenAPI description. Since version 2026.6 the open-source image includes the former "Plus" features: multiple sessions, Postgres storage, media storage options and apps.

This template stores sessions, WhatsApp keys and app data in Postgres, so they survive redeploys and volume loss, and uses Redis for the job queue of apps such as the Chatwoot integration. Received media files go to a volume. The API needs the generated API key on every request; the dashboard (`/dashboard`) and Swagger UI (`/`) need a username and password. The default engine is GOWS, which needs far less memory than the browser-based WEBJS engine.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| WAHA | [baranberkay96/waha-railway](https://github.com/baranberkay96/waha-railway) (branch: main) (root: /services/waha) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres (private network). |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `TZ` | WAHA | UTC | Time zone for logs and timestamps, e.g. Europe/Istanbul. |
| `PORT` | WAHA | 3000 | HTTP port (public domain target and healthcheck). |
| `REDIS_URL` | WAHA | - | Redis for the apps job queue (private network). |
| `WAHA_API_KEY` | WAHA | (secret) | API key, generated at deploy. Send it as the X-Api-Key header; the dashboard asks for it too. 16-512 characters, no spaces (anything else locks the API). |
| `WAHA_BASE_URL` | WAHA | - | Public URL used in media links sent to webhooks. Change it when you add a custom domain. |
| `WAHA_PRINT_QR` | WAHA | False | Print login QR codes in the logs (False: use the dashboard or API). |
| `WAHA_LOG_LEVEL` | WAHA | info | Log level: error, warn, info or debug. |
| `WAHA_LOG_FORMAT` | WAHA | JSON | Log format: JSON or PRETTY. |
| `WAHA_APPS_ENABLED` | WAHA | True | Enable WAHA apps (Chatwoot integration, MCP and others); queue-based apps use Redis. |
| `WHATSAPP_HOOK_URL` | WAHA | - | Optional. Global webhook URL that receives events of all sessions (e.g. an n8n webhook). |
| `WAHA_MEDIA_STORAGE` | WAHA | LOCAL | Where received media files are kept: LOCAL (volume) or POSTGRESQL. |
| `WHATSAPP_HOOK_EVENTS` | WAHA | message,session.status | Events sent to WHATSAPP_HOOK_URL, comma-separated ('*' = all). |
| `WAHA_DASHBOARD_ENABLED` | WAHA | True | Serve the WAHA dashboard at /dashboard. |
| `WAHA_CLIENT_DEVICE_NAME` | WAHA | WAHA | Name shown under Linked devices on the phone. |
| `WAHA_DASHBOARD_PASSWORD` | WAHA | (secret) | Dashboard login password, generated at deploy (min. 12 characters). |
| `WAHA_DASHBOARD_USERNAME` | WAHA | (secret) | Dashboard login user (/dashboard). |
| `WHATSAPP_DEFAULT_ENGINE` | WAHA | GOWS | WhatsApp engine for new sessions: GOWS (lightweight, recommended), NOWEB, or WEBJS (runs a Chromium per session, much more RAM). |
| `WHATSAPP_FILES_LIFETIME` | WAHA | 180 | Seconds a received media file stays on the volume (0 = keep forever; watch the volume size). |
| `WHATSAPP_SWAGGER_ENABLED` | WAHA | True | Serve the Swagger API docs at /. |
| `WAHA_MEDIA_POSTGRESQL_URL` | WAHA | - | Postgres for media files when WAHA_MEDIA_STORAGE=POSTGRESQL. |
| `WHATSAPP_SWAGGER_PASSWORD` | WAHA | (secret) | Swagger UI login password; same as the dashboard password by default (min. 12 characters). |
| `WHATSAPP_SWAGGER_USERNAME` | WAHA | (secret) | Swagger UI login user (the API docs at /). |
| `WHATSAPP_SESSIONS_POSTGRESQL_URL` | WAHA | - | Postgres for sessions, WhatsApp keys and app data (private network). |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --appendfsync everysec --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Automation · **Tags:** waha, whatsapp, whatsapp-api, whatsapp-http-api, chatbot · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/waha-202610-whatsapp-http-api-postgres-r)
