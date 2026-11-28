# Deploy n8n Production Queue-Mode Worker Stack (Postgres + Redis) on Railway

High-throughput n8n cluster with BullMQ worker, Postgres & Redis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-production-queue-mode-worker-stack-p)

## About

> **Transparency Notice:** Maintained by [TCO Audit](https://tcoaudit.com/tco-calculator). Provisioning links via `tcoaudit.com/go/*` may earn a partner referral commission at zero extra cost to you.

Deploy a production-ready, horizontally scalable **n8n** cluster on Railway with dedicated BullMQ Redis workers, persistent PostgreSQL storage, shared `N8N_ENCRYPTION_KEY`, and `/healthz` probes—cutting 36-month automation TCO by **65%–82%** vs. per-step SaaS billing.

Hosting n8n in production queue mode separates webhook ingestion and scheduling from heavy workflow execution. This template provisions four coordinated services out of the box:

1. **`n8n-primary`** — Web UI, webhook receiver, and scheduler (`EXECUTIONS_MODE=queue`, `/home/node/.n8n` persistent volume, `/healthz` probe, port `5678`).
2. **`n8n-worker`** — Dedicated BullMQ execution worker sharing the identical `N8N_ENCRYPTION_KEY` via `${{n8n-primary.N8N_ENCRYPTION_KEY}}`.
3. **PostgreSQL** — Durable workflow, credential, and execution history store.
4. **Redis** — Low-latency BullMQ job broker for reliable background processing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n-primary | `n8nio/n8n:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| n8n-worker | `n8nio/n8n:latest` | Worker |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DB_TYPE` | n8n-primary | postgresdb | - |
| `N8N_SMTP_HOST` | n8n-primary | smtp-relay.brevo.com | - |
| `N8N_SMTP_MODE` | n8n-primary | smtp | - |
| `N8N_SMTP_PORT` | n8n-primary | 587 | - |
| `EXECUTIONS_MODE` | n8n-primary | queue | - |
| `DB_POSTGRESDB_USER` | n8n-primary | (secret) | - |
| `DB_POSTGRESDB_PASSWORD` | n8n-primary | (secret) | - |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n-primary | (secret) | - |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n-primary | true | - |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DB_TYPE` | n8n-worker | postgresdb | - |
| `EXECUTIONS_MODE` | n8n-worker | queue | - |
| `DB_POSTGRESDB_USER` | n8n-worker | (secret) | - |
| `DB_POSTGRESDB_PASSWORD` | n8n-worker | (secret) | - |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n-worker | (secret) | - |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n-worker | true | - |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.n8n`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `n8n worker`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-production-queue-mode-worker-stack-p)
