# Deploy New API v1 LLM Gateway (Postgres + Redis) on Railway

Self-hosted LLM gateway for OpenAI, Claude and Gemini with keys and quotas.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/new-api-v1-llm-gateway-postgres-redis)

## About

New API is an open-source, self-hosted LLM gateway. It puts OpenAI, Claude, Gemini and many other model providers behind OpenAI-, Claude- and Gemini-compatible APIs, with users, API tokens, quotas and usage logs. This community template runs the official New API image with Postgres and Redis, a pinned version and a protected first start.

New API is a single Go service with a web console. Without configuration it falls back to SQLite on the container disk, signs sessions with a key that changes on every restart, and leaves a fresh instance uninitialized: whoever opens the setup page first becomes the root admin. This template fixes all three. Data lives in Postgres, Redis handles caching and multi-replica sync, and session and crypto keys are generated at deploy. Before the public port opens, a start script completes the setup on 127.0.0.1 with a generated root password, so the setup page is never exposed. The upstream image runs unmodified.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| New API | [baranberkay96/new-api-railway](https://github.com/baranberkay96/new-api-railway) (branch: main) (root: /services/new-api) | Web service |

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
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `TZ` | New API | UTC | Time zone for logs and daily quota resets. |
| `PORT` | New API | 3000 | HTTP port of the API and web console (public domain target). |
| `SQL_DSN` | New API | - | Postgres for users, tokens, channels, quotas and logs. Tables are migrated on start. |
| `CRYPTO_SECRET` | New API | (secret) | Key for New API's internal HMACs. Keep it stable once the gateway is in use. |
| `SESSION_SECRET` | New API | (secret) | Signs login sessions; keeps users logged in across restarts and replicas. |
| `SYNC_FREQUENCY` | New API | 60 | Seconds between cache syncs from the database (channels, options). |
| `TRUSTED_PROXIES` | New API | 100.64.0.0/10,127.0.0.0/8,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,fc00::/7 | Proxies whose X-Forwarded-For is trusted. 100.64.0.0/10 = Railway's edge, so rate limits see real client IPs. |
| `ERROR_LOG_ENABLED` | New API | true | Record failed relay requests in the usage log. |
| `REDIS_CONN_STRING` | New API | - | Redis for caches, rate limits and multi-replica sync. |
| `BATCH_UPDATE_ENABLED` | New API | true | Batch quota and usage writes (fewer database writes under load). |
| `NEW_API_ROOT_PASSWORD` | New API | (secret) | Root password (8-128 chars), set on the first start. Generated; read it here. |
| `NEW_API_ROOT_USERNAME` | New API | (secret) | Root (admin) login name, 1-12 characters. Used once, on the first start. |
| `SESSION_COOKIE_SECURE` | New API | true | Secure session cookies with an origin check on refresh/logout (HTTPS only). |
| `NEW_API_REGISTER_ENABLED` | New API | false | Self-registration on the first start (false = admins create users). Change later in Settings. |
| `SESSION_COOKIE_TRUSTED_URL` | New API | - | Allowed https origins for the console, comma-separated. Add custom domains here. |
| `NEW_API_RESET_ROOT_PASSWORD` | New API | (secret) | true = on the next start, set the root password to NEW_API_ROOT_PASSWORD. Then set back to false. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Tags:** new-api, llm, ai-gateway, openai-compatible, claude · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/new-api-v1-llm-gateway-postgres-redis)
