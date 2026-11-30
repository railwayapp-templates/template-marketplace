# Deploy Evolution API WhatsApp on Railway

Self-hosted WhatsApp REST API with Postgres and Redis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution-api-what-2)

## About

Evolution API runs as one service. Postgres stores data, Redis handles caching, and the volume keeps WhatsApp instance sessions across redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| evolution-api | `evoapicloud/evolution-api:v2.3.7` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `whatsap` | evolution-api | - | The project name the service belongs to. |
| `SERVER_URL` | evolution-api | - | Public base URL of the Evolution API service, used in generated links and webhooks. |
| `SERVER_PORT` | evolution-api | 8080 | HTTP port the Evolution API listens on inside the container. |
| `CACHE_REDIS_URI` | evolution-api | - | Redis connection string, linked to the Redis service in this template. |
| `DATABASE_ENABLED` | evolution-api | true | Enables database persistence for Evolution API. |
| `DATABASE_PROVIDER` | evolution-api | postgresql | Database engine used by Evolution API. |
| `CACHE_LOCAL_ENABLED` | evolution-api | false | Disables the in-memory cache so Redis is the single cache backend. |
| `CACHE_REDIS_ENABLED` | evolution-api | true | Enables Redis caching for Evolution API. |
| `AUTHENTICATION_API_KEY` | evolution-api | (secret) | Global API key sent in the apikey header to authorize all Evolution API requests. Generated automatically at deploy time. |
| `CACHE_REDIS_PREFIX_KEY` | evolution-api | evolution | Prefix applied to Redis keys written by Evolution API. |
| `DATABASE_CONNECTION_URI` | evolution-api | - | PostgreSQL connection string, linked to the Postgres service in this template. |
| `DATABASE_CONNECTION_CLIENT_NAME` | evolution-api | evolution_api | Client name shown in PostgreSQL connections for Evolution API. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/evolution/instances`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/evolution-api-what-2)
