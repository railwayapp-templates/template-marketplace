# Deploy Sim Studio | One Click | Zero Config | Hardened on Railway

One-click Sim Studio: build and deploy AI agent workflows, zero setup.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sim-studio-or-one-click-or-zero-config-o)

## About

Sim Studio is an open-source platform for building and running AI agent workflows. You connect LLMs, tools, APIs and knowledge bases on a visual canvas, then deploy the workflows as APIs, chat apps, webhooks, schedules or MCP tools. It supports OpenAI, Anthropic, Gemini and many other model providers, plus over 100 integrations.

Self-hosting Sim Studio involves several cooperating services. These are the Next.js app, a realtime WebSocket server for live collaboration, a one-off migrations job, and a cron scheduler for background jobs, schedules and polling triggers. Data is stored in PostgreSQL with pgvector for knowledge-base embeddings, Redis handles pub/sub and caching, and S3-compatible storage holds uploaded files. This template wires everything together over Railway's private network. It generates unique secrets for every install, sets up healthchecks and restart policies, and connects a Railway bucket for file storage. Only the app and the realtime server are public. Postgres, Redis and the cron service stay private.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| simstudio | `ghcr.io/simstudioai/simstudio:latest` | Web service |
| migrations | `ghcr.io/simstudioai/migrations:latest` | Worker |
| cron | `ghcr.io/simstudioai/cron:latest` | Worker |
| Redis | `redis:8.2` | Database |
| Postgres | `pgvector/pgvector:pg17` | Database |
| realtime | `ghcr.io/simstudioai/realtime:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | simstudio | 3000 | Port the Sim app listens on. |
| `HOSTNAME` | simstudio | :: | Bind address; :: listens on IPv6 for Railway private networking. |
| `NODE_ENV` | simstudio | production | Runtime mode; keep as production. |
| `REDIS_URL` | simstudio | - | Private Redis connection for pub/sub and caching. |
| `AWS_REGION` | simstudio | auto | Bucket region; Railway buckets require auto. |
| `CRON_SECRET` | simstudio | (secret) | Auto-generated token that authorizes the cron service. |
| `S3_ENDPOINT` | simstudio | - | Railway bucket S3 endpoint. |
| `DATABASE_URL` | simstudio | - | Private Postgres (pgvector) connection string. |
| `ENCRYPTION_KEY` | simstudio | - | Auto-generated key encrypting stored credentials; never change it. |
| `S3_BUCKET_NAME` | simstudio | - | Bucket for general workspace files. |
| `BETTER_AUTH_URL` | simstudio | - | Auth base URL; same as the public app URL. |
| `STORAGE_PROVIDER` | simstudio | s3 | File storage backend; s3 uses the Railway bucket. |
| `AWS_ACCESS_KEY_ID` | simstudio | - | Railway bucket access key. |
| `S3_KB_BUCKET_NAME` | simstudio | - | Bucket for knowledge base documents. |
| `SOCKET_SERVER_URL` | simstudio | - | Private URL of the realtime server for server-side calls. |
| `API_ENCRYPTION_KEY` | simstudio | - | Auto-generated key encrypting user API keys; never change it. |
| `BETTER_AUTH_SECRET` | simstudio | (secret) | Auto-generated secret that signs login sessions. |
| `INTERNAL_API_SECRET` | simstudio | (secret) | Auto-generated secret for internal service-to-service calls. |
| `NEXT_PUBLIC_APP_URL` | simstudio | - | Public URL of the app; derived from the Railway domain. |
| `S3_CHAT_BUCKET_NAME` | simstudio | - | Bucket for deployed chat assets. |
| `S3_FORCE_PATH_STYLE` | simstudio | true | Path-style S3 URLs; required for Railway bucket browser uploads. |
| `DISABLE_REGISTRATION` | simstudio | false | Set true to block new signups after creating your account. |
| `AWS_SECRET_ACCESS_KEY` | simstudio | (secret) | Railway bucket secret key. |
| `NEXT_PUBLIC_SOCKET_URL` | simstudio | - | Public realtime URL the browser connects to. |
| `S3_COPILOT_BUCKET_NAME` | simstudio | - | Bucket for chat attachments. |
| `NEXT_TELEMETRY_DISABLED` | simstudio | 1 | Disables Next.js anonymous telemetry. |
| `NEXT_PUBLIC_CHAT_DISABLED` | simstudio | true | Hides Chat; set false only with a COPILOT_API_KEY from sim.ai. |
| `SIGNUP_MX_VALIDATION_ENABLED` | simstudio | true | Rejects signups from email domains with no mail server. |
| `S3_EXECUTION_FILES_BUCKET_NAME` | simstudio | - | Bucket for workflow execution files. |
| `S3_PROFILE_PICTURES_BUCKET_NAME` | simstudio | - | Bucket for user avatars. |
| `DATABASE_URL` | migrations | - | Private Postgres connection the schema migrations run against. |
| `ENCRYPTION_KEY` | migrations | - | Shared from simstudio; used to seal stored account tokens. |
| `TZ` | cron | UTC | Timezone for job schedules. |
| `SIM_URL` | cron | - | Private URL of the app that cron calls for background jobs. |
| `CRON_SECRET` | cron | (secret) | Bearer token for job endpoints; shared from simstudio. |
| `REDISHOST` | Redis | - | Private hostname of this Redis service. |
| `REDISPORT` | Redis | 6379 | Redis port. |
| `REDISUSER` | Redis | default | Redis ACL user. |
| `REDIS_URL` | Redis | - | Private connection URL other services reference. |
| `REDISPASSWORD` | Redis | (secret) | Alias of the generated Redis password. |
| `REDIS_PASSWORD` | Redis | (secret) | Auto-generated 32-char Redis password. |
| `POSTGRES_DB` | Postgres | simstudio | Database name created on first boot. |
| `DATABASE_URL` | Postgres | - | Private connection string other services reference. |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated 48-char database password. |
| `PORT` | realtime | 3002 | Port the realtime WebSocket server listens on. |
| `HOSTNAME` | realtime | :: | Bind address; :: listens on IPv6 for Railway private networking. |
| `NODE_ENV` | realtime | production | Runtime mode; keep as production. |
| `REDIS_URL` | realtime | - | Private Redis connection for pub/sub and presence. |
| `DATABASE_URL` | realtime | - | Private Postgres (pgvector) connection string. |
| `BETTER_AUTH_URL` | realtime | - | Public app URL used to validate sessions; shared from simstudio. |
| `BETTER_AUTH_SECRET` | realtime | (secret) | Auth signing secret; must match simstudio, shared automatically. |
| `INTERNAL_API_SECRET` | realtime | (secret) | Secret for app-to-realtime calls; shared from simstudio. |
| `NEXT_PUBLIC_APP_URL` | realtime | - | Public app URL allowed for socket CORS; shared from simstudio. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c "cd /app/packages/db && bun run db:migrate"`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'n=0; until bun apps/realtime/src/bootstrap.ts; do n=$((n+1)); [ $n -ge 60 ] && exit 1; echo "realtime: database schema not ready, retry $n/60 in 10s"; sleep 10; done'`
- **Healthcheck:** `/health`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/sim-studio-or-one-click-or-zero-config-o)
