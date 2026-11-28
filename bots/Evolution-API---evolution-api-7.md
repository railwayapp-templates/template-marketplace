# Deploy Evolution API on Railway

WhatsApp REST API: Evolution API v2 with Postgres, Redis and API key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution-api-7)

## About

Evolution API is an open-source REST API for WhatsApp. You connect a number by scanning a QR code, like WhatsApp Web, with no Meta Business approval, then send and receive messages, media and group events over HTTP and webhooks. It integrates with n8n, Typebot, Chatwoot, Dify and OpenAI.

Evolution API is a Node.js service that keeps WhatsApp sessions open and exposes them as a REST API with a web manager. It stores instances, sessions, messages and contacts in PostgreSQL and uses Redis as a cache. It needs a public HTTPS URL for its manager and webhook links, and a global API key that protects every endpoint.

This template runs the latest stable Evolution API release with PostgreSQL and Redis on Railway's private network. The API key is generated, WhatsApp sessions are stored in PostgreSQL so they survive redeploys, and messages, contacts and chats are saved so you can read them back from the API.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.12` | Database |
| Evolution API | `evoapicloud/evolution-api:v2.3.8` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |
| `REDISHOST` | Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Redis | 6379 | Redis port |
| `REDISUSER` | Redis | default | Redis user |
| `REDIS_URL` | Redis | - | Private connection URL |
| `REDISPASSWORD` | Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `TZ` | Evolution API | UTC | Time zone (the image defaults to America/Sao_Paulo) |
| `PORT` | Evolution API | 8080 | Port Evolution API listens on |
| `LANGUAGE` | Evolution API | en | Manager and message language |
| `LOG_LEVEL` | Evolution API | ERROR,WARN,INFO,LOG,WEBHOOKS | Log levels to print |
| `SERVER_URL` | Evolution API | - | Public URL of this service, used in webhooks and media links |
| `CORS_ORIGIN` | Evolution API | * | Allowed browser origins |
| `LOG_BAILEYS` | Evolution API | error | WhatsApp library log level |
| `SERVER_PORT` | Evolution API | - | Same as PORT |
| `SERVER_TYPE` | Evolution API | http | Plain HTTP inside Railway; Railway terminates TLS |
| `DEL_INSTANCE` | Evolution API | false | Minutes before a disconnected instance is deleted; false keeps it |
| `CACHE_REDIS_URI` | Evolution API | - | Redis connection URL (private network) |
| `DATABASE_PROVIDER` | Evolution API | postgresql | Database type |
| `TELEMETRY_ENABLED` | Evolution API | false | Send usage telemetry to the Evolution API project |
| `CACHE_LOCAL_ENABLED` | Evolution API | false | In-memory cache (off; Redis is used) |
| `CACHE_REDIS_ENABLED` | Evolution API | true | Use Redis for cache |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Global API key (generated). Send it as the apikey header and use it to log in to the manager at /manager |
| `CACHE_REDIS_PREFIX_KEY` | Evolution API | evolution | Prefix for Redis keys |
| `DATABASE_CONNECTION_URI` | Evolution API | - | Postgres connection URL (private network) |
| `DATABASE_SAVE_DATA_CHATS` | Evolution API | true | Store chats |
| `DATABASE_SAVE_DATA_LABELS` | Evolution API | true | Store labels |
| `CACHE_REDIS_SAVE_INSTANCES` | Evolution API | false | Keep WhatsApp sessions in Postgres, not Redis |
| `DATABASE_SAVE_DATA_CONTACTS` | Evolution API | true | Store contacts |
| `DATABASE_SAVE_DATA_HISTORIC` | Evolution API | true | Store history synced from the phone |
| `DATABASE_SAVE_DATA_INSTANCE` | Evolution API | true | Store instances in Postgres |
| `DATABASE_SAVE_MESSAGE_UPDATE` | Evolution API | true | Store message status updates |
| `DATABASE_SAVE_DATA_NEW_MESSAGE` | Evolution API | true | Store new messages |
| `DATABASE_CONNECTION_CLIENT_NAME` | Evolution API | evolution | Name of this installation in the database |
| `AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES` | Evolution API | true | Show instances in fetchInstances |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/evolution/instances`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/evolution-api-7)
