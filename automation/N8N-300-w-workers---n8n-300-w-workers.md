# Deploy N8N 3.0.0 (w/ workers) on Railway

Flexible workflow automation for tech-savvy individuals

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-300-w-workers)

## About

Deploy **N8N 3.0.0 (Pre Release)** on Railway with dedicated workflow workers, Redis, and PostgreSQL. This template uses queue mode to distribute workflow executions between services, helping you handle concurrent tasks and demanding automations while keeping the editor and webhook endpoints separate from background execution.

n8n is a flexible workflow automation platform that connects applications, APIs, and services through visual workflows. This Railway template runs a primary n8n service alongside dedicated workers, with Redis coordinating queued executions and PostgreSQL storing workflows, credentials, and execution data. The primary service provides the web editor and webhook endpoints, while workers process jobs in the background. Railway's private networking connects the services, and the primary service exposes the editor through a public domain. You can scale workflow processing by adjusting worker resources or adding worker instances as your workload grows. As a pre-release deployment, this template is best suited to experimentation and compatibility testing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `railwayapp/redis` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Worker | `n8nio/n8n:3.0.0` | Worker |
| Primary | `n8nio/n8n:3.0.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Redis Host |
| `REDISPORT` | Redis | 6379 | Redis Port |
| `REDISUSER` | Redis | default | Redis User |
| `REDIS_URL` | Redis | - | Redis URL |
| `REDISPASSWORD` | Redis | (secret) | Redis Password |
| `REDIS_PASSWORD` | Redis | (secret) | Redis Password |
| `REDIS_PUBLIC_URL` | Redis | - | Redis Public URL |
| `POSTGRES_DB` | Postgres | railway | DB Name |
| `DATABASE_URL` | Postgres | - | DB URL |
| `POSTGRES_USER` | Postgres | (secret) | PG User |
| `POSTGRES_PASSWORD` | Postgres | (secret) | PG Password |
| `DATABASE_PUBLIC_URL` | Postgres | - | PG Public URL |
| `PORT` | Worker | 5678 | Host Port |
| `DB_TYPE` | Worker | postgresdb | DB Type |
| `NODE_OPTIONS` | Worker | --max_old_space_size=8192 | Node size |
| `EXECUTIONS_MODE` | Worker | queue | Queue executions |
| `N8N_WEBHOOK_URL` | Worker | - | Web UI URL |
| `DB_POSTGRESDB_HOST` | Worker | - | PG Host |
| `DB_POSTGRESDB_PORT` | Worker | - | PG Port |
| `DB_POSTGRESDB_USER` | Worker | (secret) | PG User |
| `N8N_ENCRYPTION_KEY` | Worker | - | Secret Encryption Key |
| `N8N_LISTEN_ADDRESS` | Worker | :: | Listen Address |
| `QUEUE_BULL_REDIS_HOST` | Worker | - | Redis Host |
| `QUEUE_BULL_REDIS_PORT` | Worker | - | Redis Port |
| `DB_POSTGRESDB_DATABASE` | Worker | - | PG DB |
| `DB_POSTGRESDB_PASSWORD` | Worker | (secret) | PG Password |
| `QUEUE_BULL_REDIS_PASSWORD` | Worker | (secret) | Redis Password |
| `QUEUE_BULL_REDIS_USERNAME` | Worker | (secret) | Redis User |
| `QUEUE_BULL_REDIS_DUALSTACK` | Worker | true | Keep true |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Worker | true | Keep true |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | Worker | true | Keep true |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Worker | true | Keep true |
| `PORT` | Primary | 5678 | Host Port |
| `DB_TYPE` | Primary | postgresdb | DB Type |
| `NODE_OPTIONS` | Primary | --max_old_space_size=8192 | Node size |
| `EXECUTIONS_MODE` | Primary | queue | Queue executions |
| `N8N_TRUST_PROXY` | Primary | true | Proxy |
| `N8N_WEBHOOK_URL` | Primary | - | Web UI URL |
| `DB_POSTGRESDB_HOST` | Primary | - | PG Host |
| `DB_POSTGRESDB_PORT` | Primary | - | PG Port |
| `DB_POSTGRESDB_USER` | Primary | (secret) | PG User |
| `N8N_ENCRYPTION_KEY` | Primary | - | Secret Encryption Key |
| `N8N_LISTEN_ADDRESS` | Primary | :: | Listen Address |
| `N8N_EDITOR_BASE_URL` | Primary | - | Web UI URL |
| `QUEUE_BULL_REDIS_HOST` | Primary | - | Redis Host |
| `QUEUE_BULL_REDIS_PORT` | Primary | - | Redis Port |
| `DB_POSTGRESDB_DATABASE` | Primary | - | PG DB |
| `DB_POSTGRESDB_PASSWORD` | Primary | (secret) | PG Password |
| `QUEUE_BULL_REDIS_PASSWORD` | Primary | (secret) | Redis Password |
| `QUEUE_BULL_REDIS_USERNAME` | Primary | (secret) | Redis User |
| `QUEUE_BULL_REDIS_DUALSTACK` | Primary | true | Keep true |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Primary | true | Keep true |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | Primary | true | Keep true |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | Primary | true | Keep true |

## Configuration

- **TCP Proxies:** 6379
- **Volume:** `/bitnami`
- **Start command:** `/bin/sh -c "unset PGPORT; docker-entrypoint.sh postgres --port=5432"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `n8n worker`
- **Start command:** `n8n start`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-300-w-workers)
