# Deploy n8n on Railway

n8n 3 Pro Stack with Workers, PostgreSQL and Redis. n8 n

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-20-201-v2-w-workers)

## About

n8n is a fair-code workflow automation platform with a visual editor, 400+ integrations, code nodes and AI agent building blocks. This template deploys the current stable n8n 3 release (3.5.8) in queue mode: a main editor/API service, a separate execution worker, PostgreSQL and Redis, all wired together over Railway's private network.

This template provisions a production-ready n8n 3 stack in queue mode. The main instance serves the editor, the REST API and incoming webhooks, and pushes every execution (including manual runs) to a Redis-backed queue. The worker pulls jobs from that queue and runs them, so heavy workflows never slow down the editor. PostgreSQL stores workflows, credentials, users, execution history and binary data, which keeps main and worker fully stateless. The worker only starts once the main instance has finished its database migrations, so the first deploy is clean. Railway handles TLS, the public domain, private networking and scaling: add more worker replicas when your workload grows, without touching your workflows.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n-main | `n8nio/n8n:3.5.8` | Web service |
| Redis | `railwayapp/redis` | Database |
| n8n-worker | `n8nio/n8n:3.5.8` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17.7` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | n8n-main | 5678 |
| `DB_TYPE` | n8n-main | postgresdb |
| `N8N_METRICS` | n8n-main | true |
| `NODE_OPTIONS` | n8n-main | --max_old_space_size=8192 |
| `N8N_PROXY_HOPS` | n8n-main | 1 |
| `EXECUTIONS_MODE` | n8n-main | queue |
| `N8N_TRUST_PROXY` | n8n-main | true |
| `N8N_RUNNERS_MODE` | n8n-main | internal |
| `DB_POSTGRESDB_USER` | n8n-main | (secret) |
| `N8N_LISTEN_ADDRESS` | n8n-main | :: |
| `DB_POSTGRESDB_PASSWORD` | n8n-main | (secret) |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n-main | (secret) |
| `QUEUE_BULL_REDIS_USERNAME` | n8n-main | (secret) |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n-main | true |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n-main | true |
| `N8N_BLOCK_ENV_ACCESS_IN_NODE` | n8n-main | true |
| `N8N_DEFAULT_BINARY_DATA_MODE` | n8n-main | database |
| `N8N_REINSTALL_MISSING_PACKAGES` | n8n-main | true |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | n8n-main | true |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | n8n-main | true |
| `REDISPORT` | Redis | 6379 |
| `REDISUSER` | Redis | default |
| `REDISPASSWORD` | Redis | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |
| `PORT` | n8n-worker | 5678 |
| `DB_TYPE` | n8n-worker | postgresdb |
| `N8N_METRICS` | n8n-worker | true |
| `NODE_OPTIONS` | n8n-worker | --max_old_space_size=8192 |
| `N8N_PROXY_HOPS` | n8n-worker | 1 |
| `EXECUTIONS_MODE` | n8n-worker | queue |
| `N8N_TRUST_PROXY` | n8n-worker | true |
| `N8N_RUNNERS_MODE` | n8n-worker | internal |
| `DB_POSTGRESDB_USER` | n8n-worker | (secret) |
| `N8N_LISTEN_ADDRESS` | n8n-worker | :: |
| `DB_POSTGRESDB_PASSWORD` | n8n-worker | (secret) |
| `N8N_WORKER_CONCURRENCY` | n8n-worker | 10 |
| `QUEUE_HEALTH_CHECK_PORT` | n8n-worker | 5678 |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n-worker | (secret) |
| `QUEUE_BULL_REDIS_USERNAME` | n8n-worker | (secret) |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n-worker | true |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n-worker | true |
| `N8N_BLOCK_ENV_ACCESS_IN_NODE` | n8n-worker | true |
| `N8N_DEFAULT_BINARY_DATA_MODE` | n8n-worker | database |
| `N8N_REINSTALL_MISSING_PACKAGES` | n8n-worker | true |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | n8n-worker | true |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | n8n-worker | true |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `n8n start`
- **Healthcheck:** `/healthz/readiness`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 6379
- **Volume:** `/bitnami`
- **Start command:** `/bin/sh -c 'until node -e "fetch(process.env.N8N_MAIN_READY_URL).then(r=>process.exit(r.ok?0:1),()=>process.exit(1))"; do echo waiting for n8n-main to be ready; sleep 5; done; exec n8n worker --concurrency=${N8N_WORKER_CONCURRENCY:-10}'`
- **Start command:** `/bin/sh -c "unset PGPORT; exec docker-entrypoint.sh postgres --port=5432"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-20-201-v2-w-workers)
