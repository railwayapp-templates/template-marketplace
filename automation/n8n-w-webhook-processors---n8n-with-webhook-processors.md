# Deploy n8n (w/ webhook processors) on Railway

Fair-code workflow automation platform with native AI capabilities.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-with-webhook-processors)

## About

Self-host n8n in queue mode with a dedicated Webhook Processor, a workflow Worker, and an external task Runner for JavaScript and native Python Code nodes. This Railway template deploys six services: Primary, Webhook, Worker, Runner, Postgres, and Redis.

![n8n workflow editor](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-screenshot-readme.png)

Primary serves the n8n editor and API, receives test webhooks, and schedules workflow executions. Webhook handles incoming production webhook requests. Redis queues each execution for Worker, which runs the workflow and sends JavaScript or Python Code-node tasks to Runner.

After deployment, open Primary’s public URL and create your owner account. To verify webhook routing, create a workflow with a **Webhook** node and click **Listen for test event**. Call the Test URL, then publish the workflow and call its Production URL. The test request should reach Primary and the production request should reach Webhook. Both workflows execute on Worker.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Worker | `n8nio/n8n:3.4.2` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Webhook | `n8nio/n8n:3.4.2` | Web service |
| Primary | `n8nio/n8n:3.4.2` | Web service |
| Redis | `redis:8.2` | Database |
| Runner | `n8nio/runners:3.4.2` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Worker | 5678 | - |
| `DB_TYPE` | Worker | postgresdb | - |
| `EXECUTIONS_MODE` | Worker | queue | - |
| `N8N_RUNNERS_MODE` | Worker | external | - |
| `DB_POSTGRESDB_USER` | Worker | (secret) | - |
| `N8N_LISTEN_ADDRESS` | Worker | :: | - |
| `DB_POSTGRESDB_PASSWORD` | Worker | (secret) | - |
| `N8N_RUNNERS_AUTH_TOKEN` | Worker | (secret) | - |
| `N8N_RUNNERS_BROKER_PORT` | Worker | 5679 | - |
| `QUEUE_BULL_REDIS_PASSWORD` | Worker | (secret) | - |
| `QUEUE_BULL_REDIS_USERNAME` | Worker | (secret) | - |
| `QUEUE_HEALTH_CHECK_ACTIVE` | Worker | true | - |
| `QUEUE_BULL_REDIS_DUALSTACK` | Worker | true | - |
| `N8N_DEFAULT_BINARY_DATA_MODE` | Worker | database | - |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | Worker | 45 | - |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | Worker | :: | - |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |
| `PORT` | Webhook | 5678 | - |
| `DB_TYPE` | Webhook | postgresdb | - |
| `N8N_PROXY_HOPS` | Webhook | 1 | - |
| `EXECUTIONS_MODE` | Webhook | queue | - |
| `DB_POSTGRESDB_USER` | Webhook | (secret) | - |
| `N8N_LISTEN_ADDRESS` | Webhook | :: | - |
| `DB_POSTGRESDB_PASSWORD` | Webhook | (secret) | - |
| `QUEUE_BULL_REDIS_PASSWORD` | Webhook | (secret) | - |
| `QUEUE_BULL_REDIS_USERNAME` | Webhook | (secret) | - |
| `QUEUE_BULL_REDIS_DUALSTACK` | Webhook | true | - |
| `N8N_DEFAULT_BINARY_DATA_MODE` | Webhook | database | - |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | Webhook | 45 | - |
| `PORT` | Primary | 5678 | - |
| `DB_TYPE` | Primary | postgresdb | - |
| `N8N_PROXY_HOPS` | Primary | 1 | - |
| `EXECUTIONS_MODE` | Primary | queue | - |
| `DB_POSTGRESDB_USER` | Primary | (secret) | - |
| `N8N_LISTEN_ADDRESS` | Primary | :: | - |
| `DB_POSTGRESDB_PASSWORD` | Primary | (secret) | - |
| `QUEUE_BULL_REDIS_PASSWORD` | Primary | (secret) | - |
| `QUEUE_BULL_REDIS_USERNAME` | Primary | (secret) | - |
| `QUEUE_BULL_REDIS_DUALSTACK` | Primary | true | - |
| `N8N_DEFAULT_BINARY_DATA_MODE` | Primary | database | - |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | Primary | 45 | - |
| `N8N_DISABLE_PRODUCTION_MAIN_PROCESS` | Primary | true | - |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `N8N_RUNNERS_AUTH_TOKEN` | Runner | (secret) | - |

## Configuration

- **Start command:** `tini -- /docker-entrypoint.sh worker`
- **Healthcheck:** `/healthz/readiness`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `tini -- /docker-entrypoint.sh webhook`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-with-webhook-processors)
