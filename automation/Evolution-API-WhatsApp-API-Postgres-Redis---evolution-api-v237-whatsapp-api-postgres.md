# Deploy Evolution API WhatsApp API (Postgres + Redis) on Railway

Self-hosted WhatsApp REST API with Manager UI, webhooks and API-key auth.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution-api-v237-whatsapp-api-postgres)

## About

Evolution API is an open-source REST API for WhatsApp: connect a number by QR code, send and receive messages, manage groups and contacts, and push events to webhooks, n8n, Chatwoot or Typebot. This template runs Evolution API 2.3.7 with Postgres, Redis, the built-in Manager UI and a generated API key.

> This template runs Evolution API (evolution-foundation/evolution-api). Evolution API is licensed under Apache-2.0 with additional conditions (see License below). This is a community template, not affiliated with Evolution Foundation, Meta or WhatsApp.

Evolution API keeps a long-lived WhatsApp Web connection per instance (one instance = one phone number), stores instances, credentials, messages and contacts in Postgres, and uses Redis for its cache and WhatsApp session keys. This template wires all three over Railway's private network. The API listens on one public HTTPS domain; every endpoint requires the global API key, and the Manager UI at `/manager` asks for the same key.

On boot the service waits for Postgres and Redis, applies the database migrations, then starts. The application files come unmodified from the official `evoapicloud/evolution-api:v2.3.7` image (pinned by digest) and run on a current Node.js 24 LTS. Two small fixes are applied on top, both listed below.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| Evolution API | [baranberkay96/evolution-api-railway](https://github.com/baranberkay96/evolution-api-railway) (branch: main) (root: /services/evolution-api) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres (private network). |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `TZ` | Evolution API | UTC | Time zone for logs and scheduled tasks, e.g. Europe/Istanbul. |
| `PORT` | Evolution API | 8080 | HTTP port (public domain target and healthcheck). |
| `LANGUAGE` | Evolution API | en | Language of system messages: en, pt-BR or es. |
| `LOG_COLOR` | Evolution API | false | Colored log output. |
| `LOG_LEVEL` | Evolution API | ERROR,WARN,INFO,LOG,WEBHOOKS | Comma-separated log levels: ERROR, WARN, DEBUG, INFO, LOG, VERBOSE, DARK, WEBHOOKS, WEBSOCKET. |
| `SERVER_URL` | Evolution API | - | Public URL of this service (webhooks, media links, Manager). Change it when you add a custom domain. |
| `CORS_ORIGIN` | Evolution API | * | Allowed browser origins, comma-separated. Every request still needs the API key. |
| `LOG_BAILEYS` | Evolution API | error | Log level of the WhatsApp Web library (fatal, error, warn, info, debug, trace). |
| `N8N_ENABLED` | Evolution API | true | Offer the n8n bot integration (configured per instance). |
| `DEL_INSTANCE` | Evolution API | false | Minutes after which a disconnected instance is deleted; false keeps instances. |
| `DIFY_ENABLED` | Evolution API | true | Offer the Dify integration (configured per instance). |
| `QRCODE_LIMIT` | Evolution API | 30 | How many QR codes an instance generates before it stops waiting for a scan. |
| `EVOAI_ENABLED` | Evolution API | true | Offer the EvoAI integration (configured per instance). |
| `OPENAI_ENABLED` | Evolution API | true | Offer the OpenAI bot and audio transcription integration (your own OpenAI key per instance). |
| `CACHE_REDIS_URI` | Evolution API | - | Redis connection over the private network. |
| `FLOWISE_ENABLED` | Evolution API | true | Offer the Flowise integration (configured per instance). |
| `TYPEBOT_ENABLED` | Evolution API | true | Offer the Typebot integration (configured per instance). |
| `WA_BUSINESS_URL` | Evolution API | https://graph.facebook.com | Meta Graph API base URL for Cloud API instances. |
| `CHATWOOT_ENABLED` | Evolution API | true | Offer the Chatwoot integration (configured per instance). |
| `DATABASE_PROVIDER` | Evolution API | postgresql | Database engine. This template supports postgresql only. |
| `TELEMETRY_ENABLED` | Evolution API | false | Send anonymous usage telemetry to the Evolution API project. Off by default. |
| `WEBHOOK_GLOBAL_URL` | Evolution API | - | Optional. Global webhook URL, e.g. an n8n webhook. |
| `CACHE_LOCAL_ENABLED` | Evolution API | false | In-process cache instead of Redis. Leave false while Redis is enabled. |
| `CACHE_REDIS_ENABLED` | Evolution API | true | Use Redis for the cache and WhatsApp session keys (recommended). |
| `WA_BUSINESS_VERSION` | Evolution API | v23.0 | Meta Graph API version for Cloud API instances. |
| `WA_BUSINESS_LANGUAGE` | Evolution API | en_US | Default template language for Cloud API instances. |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Global API key, generated at deploy. Send it as the apikey header; the Manager login asks for it too. 16-512 printable characters, no spaces. |
| `WEBHOOK_GLOBAL_ENABLED` | Evolution API | false | Send events of all instances to WEBHOOK_GLOBAL_URL. Per-instance webhooks work without it. |
| `DATABASE_CONNECTION_URI` | Evolution API | - | Postgres connection over the private network. Instances, WhatsApp credentials, messages, contacts and chats are stored here. |
| `CONFIG_SESSION_PHONE_NAME` | Evolution API | Chrome | Browser shown under Linked devices on the phone. |
| `WA_BUSINESS_TOKEN_WEBHOOK` | Evolution API | (secret) | Verify token for the official WhatsApp Cloud API webhook ({SERVER_URL}/webhook/meta). Only used by WHATSAPP-BUSINESS instances. |
| `CACHE_REDIS_SAVE_INSTANCES` | Evolution API | false | Keep instance credentials in Redis instead of Postgres. Leave false. |
| `CONFIG_SESSION_PHONE_CLIENT` | Evolution API | Evolution API | Name shown under Linked devices on the phone. |
| `DATABASE_CONNECTION_CLIENT_NAME` | Evolution API | evolution_exchange | Name this installation stores with its instances. Keep it unchanged, or existing instances are no longer loaded. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --appendfsync everysec --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/evolution/instances`

**Category:** Automation · **Tags:** evolution-api, whatsapp, whatsapp-api, baileys, chatbot · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/evolution-api-v237-whatsapp-api-postgres)
