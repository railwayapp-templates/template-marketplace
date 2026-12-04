# Deploy n8n (w/ workers) on Railway

Fair-code workflow automation platform with native AI capabilities.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-with-workers)

## About

Self-host n8n in queue mode with a dedicated workflow Worker and an external task Runner for JavaScript and native Python Code nodes. This Railway template deploys five services: Primary, Worker, Runner, Postgres, and Redis.

![n8n workflow editor](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-screenshot-readme.png)

Primary serves the n8n editor and API, receives webhooks, and schedules workflow executions. Redis queues each execution for Worker. Worker runs the workflow and sends JavaScript or Python Code-node tasks to Runner, where the code executes in a separate container. Manual runs from the editor follow the same execution path as production runs.

After deployment, open Primary’s public URL, create your owner account, and build a workflow with a **Manual Trigger** and a **Code** node. Running it verifies that the editor, queue, Worker, and Runner work together.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Runner | `n8nio/runners:3.4.2` | Worker |
| Primary | `n8nio/n8n:3.4.2` | Web service |
| Worker | `n8nio/n8n:3.4.2` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `N8N_RUNNERS_AUTH_TOKEN` | Runner | (secret) |
| `PORT` | Primary | 5678 |
| `DB_TYPE` | Primary | postgresdb |
| `N8N_PROXY_HOPS` | Primary | 1 |
| `EXECUTIONS_MODE` | Primary | queue |
| `DB_POSTGRESDB_USER` | Primary | (secret) |
| `N8N_LISTEN_ADDRESS` | Primary | :: |
| `DB_POSTGRESDB_PASSWORD` | Primary | (secret) |
| `QUEUE_BULL_REDIS_PASSWORD` | Primary | (secret) |
| `QUEUE_BULL_REDIS_USERNAME` | Primary | (secret) |
| `QUEUE_BULL_REDIS_DUALSTACK` | Primary | true |
| `N8N_DEFAULT_BINARY_DATA_MODE` | Primary | database |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | Primary | 45 |
| `PORT` | Worker | 5678 |
| `DB_TYPE` | Worker | postgresdb |
| `EXECUTIONS_MODE` | Worker | queue |
| `N8N_RUNNERS_MODE` | Worker | external |
| `DB_POSTGRESDB_USER` | Worker | (secret) |
| `N8N_LISTEN_ADDRESS` | Worker | :: |
| `DB_POSTGRESDB_PASSWORD` | Worker | (secret) |
| `N8N_RUNNERS_AUTH_TOKEN` | Worker | (secret) |
| `N8N_RUNNERS_BROKER_PORT` | Worker | 5679 |
| `QUEUE_BULL_REDIS_PASSWORD` | Worker | (secret) |
| `QUEUE_BULL_REDIS_USERNAME` | Worker | (secret) |
| `QUEUE_HEALTH_CHECK_ACTIVE` | Worker | true |
| `QUEUE_BULL_REDIS_DUALSTACK` | Worker | true |
| `N8N_DEFAULT_BINARY_DATA_MODE` | Worker | database |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | Worker | 45 |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | Worker | :: |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `REDISPORT` | Redis | 6379 |
| `REDISUSER` | Redis | default |
| `REDISPASSWORD` | Redis | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |

## Configuration

- **Healthcheck:** `/healthz/readiness`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `tini -- /docker-entrypoint.sh worker`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-with-workers)
