# Deploy Turbo Whatsapp Api on Railway

Self-hosted WhatsApp REST API with Evolution API, Postgres & Redis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/turbo-whatsapp-api)

## About

Turbo WhatsApp API is a hardened, production-ready distribution of Evolution API v2.3.9 pre-configured with PostgreSQL and Redis. It allows you to run a scalable, multi-tenant WhatsApp gateway using Docker on Railway without external licensing gates.

Hosting Turbo WhatsApp API gives you full control over your WhatsApp sessions, webhooks, and message queues. This template automatically provisions PostgreSQL for persistent instances, contacts, messages, and chat history, alongside Redis for fast session caching and distributed event handling. Security backports such as SSRF protection on outbound media URLs, instance override protection, secret redaction in fetchInstances, and a patched Node.js 24.22.1 runtime are built in.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| turbo-whatsapp-api | `ghcr.io/diegaosx/turbo-whatsapp-api:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Internal private hostname for the Redis service. |
| `REDISPORT` | Redis | 6379 | Port number used to connect to the Redis server (default: 6379). |
| `REDISUSER` | Redis | default | Username for Redis ACL authentication (default: default). |
| `REDIS_URL` | Redis | - | Full Redis connection URI constructed from user, password, host, and port. |
| `REDISPASSWORD` | Redis | (secret) | Alias for the generated Redis password. |
| `REDIS_PASSWORD` | Redis | (secret) | Auto-generated 32-character password for Redis authentication. |
| `POSTGRES_DB` | Postgres | railway | Initial database name created by the PostgreSQL Docker image. |
| `DATABASE_URL` | Postgres | - | Full PostgreSQL connection string used by client applications. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser username created when initializing the PostgreSQL instance. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated password for the PostgreSQL superuser account. |
| `PORT` | turbo-whatsapp-api | 8080 | HTTP port exposed by Railway for the Turbo WhatsApp API service (default: 8080). |
| `SERVER_URL` | turbo-whatsapp-api | - | Public HTTPS base URL where the Evolution API instance is reachable. |
| `SERVER_PORT` | turbo-whatsapp-api | 8080 | Internal listening port for the Evolution API HTTP server (e.g., 8080). |
| `SERVER_TYPE` | turbo-whatsapp-api | http | Protocol mode for the API server (http or https). |
| `DEL_INSTANCE` | turbo-whatsapp-api | false | Minutes of inactivity before disconnected WhatsApp instances are automatically deleted (false to disable). |
| `CACHE_REDIS_URI` | turbo-whatsapp-api | - | Redis connection URI used for caching sessions and instances. |
| `DATABASE_PROVIDER` | turbo-whatsapp-api | postgresql | Database provider used by Prisma (postgresql, mysql, or psql_bouncer). |
| `TELEMETRY_ENABLED` | turbo-whatsapp-api | false | Enable or disable anonymous telemetry collection (true or false). |
| `CACHE_LOCAL_ENABLED` | turbo-whatsapp-api | false | Enable or disable local in-memory caching (true or false). |
| `CACHE_REDIS_ENABLED` | turbo-whatsapp-api | true | Enable or disable distributed Redis caching (true or false). |
| `AUTHENTICATION_API_KEY` | turbo-whatsapp-api | (secret) | Global master API key required in the apikey header to authenticate requests. |
| `CACHE_REDIS_PREFIX_KEY` | turbo-whatsapp-api | evolution | Key prefix applied to all Redis cache entries for namespace isolation. |
| `DATABASE_CONNECTION_URI` | turbo-whatsapp-api | - | PostgreSQL connection URI used by Evolution API to persist data. |
| `DATABASE_SAVE_DATA_CHATS` | turbo-whatsapp-api | true | Save WhatsApp chat metadata to the database (true or false). |
| `CONFIG_SESSION_PHONE_NAME` | turbo-whatsapp-api | Chrome | Browser name displayed in WhatsApp Web linked devices. |
| `DATABASE_SAVE_DATA_LABELS` | turbo-whatsapp-api | true | Save WhatsApp Business labels to the database (true or false). |
| `CACHE_REDIS_SAVE_INSTANCES` | turbo-whatsapp-api | false | Persist WhatsApp instance session data in Redis (true or false). |
| `CONFIG_SESSION_PHONE_CLIENT` | turbo-whatsapp-api | Turbo Whatsapp Api | Device client name displayed in WhatsApp Web linked devices. |
| `DATABASE_SAVE_DATA_CONTACTS` | turbo-whatsapp-api | true | Save WhatsApp contacts to the database (true or false). |
| `DATABASE_SAVE_DATA_HISTORIC` | turbo-whatsapp-api | true | Sync and store historical WhatsApp messages on connection (true or false). |
| `DATABASE_SAVE_DATA_INSTANCE` | turbo-whatsapp-api | true | Persist WhatsApp instance settings and status in the database (true or false). |
| `DATABASE_SAVE_MESSAGE_UPDATE` | turbo-whatsapp-api | true | Store message delivery and read status updates in the database (true or false). |
| `DATABASE_SAVE_DATA_NEW_MESSAGE` | turbo-whatsapp-api | true | Store incoming and outgoing WhatsApp messages in the database (true or false). |
| `OUTBOUND_ALLOW_PRIVATE_NETWORK` | turbo-whatsapp-api | false | Allow outbound requests to private network IPs (true or false). |
| `DATABASE_CONNECTION_CLIENT_NAME` | turbo-whatsapp-api | evolution_exchange | Client identifier used to isolate schema or connections in the database. |
| `AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES` | turbo-whatsapp-api | true | Expose instance API keys in the fetchInstances endpoint response (true or false). |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation

[View on Railway →](https://railway.com/deploy/turbo-whatsapp-api)
