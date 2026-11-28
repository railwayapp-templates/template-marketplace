# Deploy Evolution API OpenAI on Railway

WhatsApp AI assistant using Evolution API's OpenAI bot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-evolution-api-openai-chatbot)

## About

Railway template for Evolution API v2.3.7 with Postgres and Redis: self-host the WhatsApp API and answer chats with OpenAI. The integration ships disabled, so set OPENAI_ENABLED=true. For developers running their own support bots.

Your data stays in your project: the pinned v2.3.7 image, its Postgres instance, the Redis cache and the WhatsApp session files on the /evolution/instances volume. The API key is generated in your environment, not a vendor dashboard.

Railway wires DATABASE_CONNECTION_URI and CACHE_REDIS_URI, sets SERVER_URL and turns telemetry off, so /manager works right after deploy. You add OPENAI_ENABLED=true yourself; the template leaves the OpenAI bot off.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| evolution-api | `evoapicloud/evolution-api:v2.3.7@sha256:1bd8afc4a6cf48822e6cf02469aeae7bd35a12a6b616eacd1291926307f4d339` | Web service |
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | evolution-api | 8080 | Port Railway routes to (8080). |
| `LANGUAGE` | evolution-api | en | Language for API messages. |
| `LOG_LEVEL` | evolution-api | ERROR,WARN,INFO | Log levels to print. |
| `SERVER_URL` | evolution-api | - | Public HTTPS URL of this service. |
| `LOG_BAILEYS` | evolution-api | error | Baileys library log level. |
| `SERVER_PORT` | evolution-api | 8080 | API listen port (8080). |
| `SERVER_TYPE` | evolution-api | http | Server protocol (http; Railway adds HTTPS). |
| `DEL_INSTANCE` | evolution-api | false | Minutes before deleting disconnected instances; false keeps them. |
| `QRCODE_LIMIT` | evolution-api | 30 | How many QR codes to generate before giving up. |
| `CACHE_REDIS_URI` | evolution-api | - | Redis connection from the Redis service. |
| `DATABASE_ENABLED` | evolution-api | true | Store data in Postgres. |
| `DATABASE_PROVIDER` | evolution-api | postgresql | Database type (postgresql). |
| `TELEMETRY_ENABLED` | evolution-api | false | Send telemetry; off. |
| `CACHE_LOCAL_ENABLED` | evolution-api | false | In-memory cache; off when Redis is used. |
| `CACHE_REDIS_ENABLED` | evolution-api | true | Use Redis as cache. |
| `AUTHENTICATION_API_KEY` | evolution-api | (secret) | Global API key; send as apikey header and use for /manager login. |
| `CACHE_REDIS_PREFIX_KEY` | evolution-api | evolution | Prefix for Redis keys. |
| `DATABASE_CONNECTION_URI` | evolution-api | - | Postgres connection from the Postgres service. |
| `DATABASE_SAVE_DATA_CHATS` | evolution-api | true | Save chats to Postgres. |
| `CONFIG_SESSION_PHONE_NAME` | evolution-api | Chrome | Browser name shown in WhatsApp Linked devices. |
| `DATABASE_SAVE_DATA_LABELS` | evolution-api | true | Save labels to Postgres. |
| `CACHE_REDIS_SAVE_INSTANCES` | evolution-api | false | Keep instance sessions in Redis. |
| `CONFIG_SESSION_PHONE_CLIENT` | evolution-api | Evolution API | Client name shown in WhatsApp Linked devices. |
| `DATABASE_SAVE_DATA_CONTACTS` | evolution-api | true | Save contacts to Postgres. |
| `DATABASE_SAVE_DATA_HISTORIC` | evolution-api | true | Save message history sync to Postgres. |
| `DATABASE_SAVE_DATA_INSTANCE` | evolution-api | true | Save instances to Postgres. |
| `DATABASE_SAVE_MESSAGE_UPDATE` | evolution-api | true | Save message status updates to Postgres. |
| `DATABASE_SAVE_DATA_NEW_MESSAGE` | evolution-api | true | Save new messages to Postgres. |
| `DATABASE_CONNECTION_CLIENT_NAME` | evolution-api | evolution_exchange | Client name that separates data per install. |
| `REDISHOST` | Redis | - | Private host of Redis. |
| `REDISPORT` | Redis | 6379 | Redis port. |
| `REDISUSER` | Redis | default | Redis user. |
| `REDIS_URL` | Redis | - | Private connection URL used by Evolution API. |
| `REDISPASSWORD` | Redis | (secret) | Redis password. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated per deploy. |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by Evolution API. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated per deploy. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/evolution/instances`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/deploy-evolution-api-openai-chatbot)
