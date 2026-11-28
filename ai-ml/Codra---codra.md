# Deploy Codra on Railway

Self-hosted AI code review engine for GitHub pull requests

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/codra)

## About

Codra is an open-source, queue-backed AI code review engine for GitHub pull requests. This template deploys automated PR review workers, a built-in React dashboard, PostgreSQL storage, and Redis (BullMQ) queues.

The template provisions three services: Postgres (review history, repo config overrides, encrypted LLM credentials), Redis (BullMQ review queues and dashboard session cache), and Codra itself (API, dashboard, and review workers in one container). Database migrations run automatically as a pre-deploy command before traffic is routed.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Codra | `devarshishimpi/codra:latest` | Web service |
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Codra | 3000 | Port the Codra HTTP server listens on. |
| `APP_URL` | Codra | - | Public base URL of this Codra deployment. |
| `REDIS_URL` | Codra | - | Redis connection string for BullMQ queues and dashboard sessions (reference to the Redis service). |
| `START_API` | Codra | true | Run the API server and dashboard in this service. |
| `ENVIRONMENT` | Codra | production | Runtime environment name. |
| `DATABASE_URL` | Codra | - | PostgreSQL connection string (private network reference to the Postgres service). |
| `START_WORKER` | Codra | true | Run the BullMQ PR review workers in this service. |
| `GITHUB_APP_ID` | Codra | - | Numeric GitHub App ID from your GitHub App's developer settings. |
| `APP_PRIVATE_KEY` | Codra | - | GitHub App private key in PEM format (-----BEGIN RSA PRIVATE KEY----- or -----BEGIN PRIVATE KEY-----). |
| `GITHUB_CLIENT_ID` | Codra | - | GitHub OAuth App Client ID used for dashboard authentication. |
| `AUTH_CALLBACK_URL` | Codra | - | GitHub OAuth callback URL used for dashboard login. |
| `GITHUB_CLIENT_SECRET` | Codra | (secret) | GitHub OAuth App Client Secret used for dashboard authentication. |
| `DASHBOARD_ALLOWED_USERS` | Codra | - | Comma-separated GitHub usernames allowed to access the dashboard (e.g. alice,bob). |
| `GITHUB_APP_WEBHOOK_SECRET` | Codra | (secret) | Webhook secret configured on your GitHub App. |
| `LLM_CONFIG_ENCRYPTION_KEY` | Codra | - | 32-byte hex key (64 hex chars) encrypting LLM provider keys in PostgreSQL. Pre-generated; or supply your own via `openssl rand -hex 32`. Keep it stable after first deploy. |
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

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Tags:** code-review, ai, github-app, postgres, redis, bullmq, typescript

[View on Railway →](https://railway.com/deploy/codra)
