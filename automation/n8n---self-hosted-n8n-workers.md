# Deploy n8n on Railway

Self-hosted n8n in queue mode: scale workers with Redis and Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/self-hosted-n8n-workers)

## About

![n8n workflow automation logo](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-logo.png)

n8n is the workflow automation platform with **208,000+ GitHub stars**, connecting 400+ apps, APIs and AI models in a visual editor with code when you need it. This template runs n8n in **queue mode** on Railway: a main instance for the editor and webhooks, a separate worker that executes workflows, Redis as the job queue and Postgres for storage. Add more workers whenever volume grows. Zapier's Pro plan includes 750 tasks for $19.99/month, and n8n Cloud Pro is €50/month for 10,000 executions. Self-hosted n8n has no execution cap and costs about $10–20/month for the whole stack.

---

A single n8n instance does everything in one process: it serves the editor, receives webhooks and runs every workflow. That's fine until a heavy workflow, a burst of webhooks or a long AI agent run makes the editor sluggish or drops requests. **Queue mode** splits the work: the main instance only receives triggers and queues them in Redis, and workers execute them. One slow workflow no longer blocks everything else, and you add capacity by adding workers instead of rebuilding your server.

On Railway, queue mode is ready from the first deploy. Redis and Postgres are wired in through reference variables, HTTPS is automatic, the proxy headers are trusted so n8n sees real HTTPS requests, and manual runs from the editor are also sent to workers. To scale, raise the Worker service's replica count in Railway, with no extra configuration.

**Keep the encryption key safe.** `N8N_ENCRYPTION_KEY` is generated on Primary and shared with the Worker. It encrypts every saved credential, so never change it after setup, or all stored credentials become unreadable.

Typical cost: **~$10–20/month** on Railway for Primary, one Worker, Redis and Postgres, with no limit on executions. Each extra worker adds roughly the cost of one small service. n8n Cloud Pro is €50/month for 10,000 executions.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Worker | `n8nio/n8n` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Redis | `railwayapp/redis` | Database |
| Primary | `n8nio/n8n` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Worker | 5678 | The HTTP port the application responds to |
| `DB_TYPE` | Worker | postgresdb | Database type |
| `NODE_OPTIONS` | Worker | --max_old_space_size=8192 | The memory limit for the task runner Node.js process |
| `EXECUTIONS_MODE` | Worker | queue | Whether executions should run directly or using queue |
| `N8N_WEBHOOK_URL` | Worker | - | Used to manually provide the Webhook URL when running n8n behind a reverse proxy |
| `DB_POSTGRESDB_HOST` | Worker | - | Database host |
| `DB_POSTGRESDB_PORT` | Worker | - | Database port |
| `DB_POSTGRESDB_USER` | Worker | (secret) | Database user |
| `N8N_ENCRYPTION_KEY` | Worker | - | Generates a secure random 32-character string |
| `N8N_LISTEN_ADDRESS` | Worker | :: | The IP address n8n should listen on |
| `QUEUE_BULL_REDIS_HOST` | Worker | - | Redis host |
| `QUEUE_BULL_REDIS_PORT` | Worker | - | Redis port |
| `DB_POSTGRESDB_DATABASE` | Worker | - | Database name |
| `DB_POSTGRESDB_PASSWORD` | Worker | (secret) | Database password |
| `QUEUE_BULL_REDIS_PASSWORD` | Worker | (secret) | Redis password |
| `QUEUE_BULL_REDIS_USERNAME` | Worker | (secret) | Redis user |
| `QUEUE_BULL_REDIS_DUALSTACK` | Worker | true | Enable dual-stack support (IPv4 and IPv6) on Redis connections |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Worker | true | Enable alpine private networking |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | Worker | true | Run manual executions from the editor on workers instead of the main instance. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Worker | true | Require strict file permissions (0600) on n8n's settings file. |
| `POSTGRES_DB` | Postgres | railway | Name of the database created on first start. |
| `DATABASE_URL` | Postgres | - | Private Postgres connection URL for other services in this project. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first start. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated at deploy time. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public Postgres connection URL through Railway's TCP proxy, for access from outside Railway. |
| `REDISHOST` | Redis | - | Private hostname of Redis on Railway's internal network. |
| `REDISPORT` | Redis | 6379 | Port Redis listens on. |
| `REDISUSER` | Redis | default | Redis ACL username. |
| `REDIS_URL` | Redis | - | Private Redis connection URL for other services in this project. |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect this name. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated at deploy time. |
| `REDIS_PUBLIC_URL` | Redis | - | Public Redis connection URL through Railway's TCP proxy, for access from outside Railway. |
| `PORT` | Primary | 5678 | The HTTP port the application responds to |
| `DB_TYPE` | Primary | postgresdb | Database type |
| `WEBHOOK_URL` | Primary | - | Public base URL n8n uses to build webhook and form URLs. |
| `NODE_OPTIONS` | Primary | --max_old_space_size=8192 | The memory limit for the task runner Node.js process |
| `EXECUTIONS_MODE` | Primary | queue | Whether executions should run directly or using queue |
| `N8N_TRUST_PROXY` | Primary | true | Trust X-Forwarded headers from Railway's proxy so n8n sees HTTPS and the real client IP. |
| `N8N_WEBHOOK_URL` | Primary | - | Used to manually provide the Webhook URL when running n8n behind a reverse proxy |
| `DB_POSTGRESDB_HOST` | Primary | - | Database host |
| `DB_POSTGRESDB_PORT` | Primary | - | Database port |
| `DB_POSTGRESDB_USER` | Primary | (secret) | Database user |
| `N8N_ENCRYPTION_KEY` | Primary | - | Generates a secure random 32-character string |
| `N8N_LISTEN_ADDRESS` | Primary | :: | The IP address n8n should listen on |
| `N8N_EDITOR_BASE_URL` | Primary | - | Public URL where users can access the editor |
| `QUEUE_BULL_REDIS_HOST` | Primary | - | Redis host |
| `QUEUE_BULL_REDIS_PORT` | Primary | - | Redis port |
| `DB_POSTGRESDB_DATABASE` | Primary | - | Database name |
| `DB_POSTGRESDB_PASSWORD` | Primary | (secret) | Database password |
| `QUEUE_BULL_REDIS_PASSWORD` | Primary | (secret) | Redis password |
| `QUEUE_BULL_REDIS_USERNAME` | Primary | (secret) | Redis user |
| `QUEUE_BULL_REDIS_DUALSTACK` | Primary | true | Enable dual-stack support (IPv4 and IPv6) on Redis connections |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Primary | true | Enable alpine private networking |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | Primary | true | Run manual executions from the editor on workers instead of the main instance. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Primary | true | Require strict file permissions (0600) on n8n's settings file. |

## Configuration

- **Start command:** `n8n worker`
- **Start command:** `/bin/sh -c "unset PGPORT; docker-entrypoint.sh postgres --port=5432"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **TCP Proxies:** 6379
- **Volume:** `/bitnami`
- **Start command:** `n8n start`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation

[View on Railway →](https://railway.com/deploy/self-hosted-n8n-workers)
