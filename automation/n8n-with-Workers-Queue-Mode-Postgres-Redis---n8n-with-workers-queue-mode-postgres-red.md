# Deploy n8n with Workers (Queue Mode, Postgres + Redis) on Railway

n8n in queue mode: editor plus scalable workers, Postgres and Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-with-workers-queue-mode-postgres-red)

## About

[n8n](https://n8n.io) is an open source workflow automation tool: connect 400+ apps and APIs, build AI agents, run webhooks and schedules, and write JavaScript or Python where a node is not enough. This template runs n8n in **queue mode**: the main instance serves the editor and webhooks, and separate worker services run the executions, so heavy workflows never slow down the editor and you can add workers when you need more throughput.

The template deploys four services. **n8n** runs the official `n8nio/n8n:stable` image, serves the editor over Railway's HTTPS domain and receives webhooks. **n8n Worker** runs the same image with `n8n worker` and executes the jobs. **Redis** holds the job queue and **Postgres** stores workflows, credentials and execution history. Postgres, Redis and the main n8n service each have their own volume.

Everything is wired for you over Railway's private network: the database and queue connections, the public URL for webhooks and OAuth callbacks, a generated Redis password and one shared `N8N_ENCRYPTION_KEY` for the main instance and every worker.

### How this template differs

Compared with the single-service n8n template, this one splits work between a main instance and workers through Redis, which is what n8n recommends for production load. Compared with other queue-mode templates, it keeps n8n's own files on a volume, stores binary data in Postgres so every worker can read it, sets worker concurrency with one variable, and prunes execution data after 7 days so a small database lasts. It tracks the `stable` release tag, so a redeploy is all an update takes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n | `n8nio/n8n:stable` | Web service |
| n8n Worker | `n8nio/n8n:stable` | Worker |
| Redis | `redis:7.4-alpine` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | n8n | UTC | System time zone of the container. |
| `DB_TYPE` | n8n | postgresdb | Database type. Uses the Postgres service of this template. |
| `N8N_HOST` | n8n | - | Public host name of n8n. Change it if you add a custom domain. |
| `N8N_PORT` | n8n | 5678 | Port n8n listens on. Railway routes your domain here. Do not change. |
| `N8N_PROTOCOL` | n8n | https | Public protocol. Railway serves HTTPS. |
| `N8N_PROXY_HOPS` | n8n | 1 | Number of proxies in front of n8n. Railway uses one. |
| `EXECUTIONS_MODE` | n8n | queue | Runs executions on workers through Redis. Do not change. |
| `N8N_WEBHOOK_URL` | n8n | - | Base URL for webhooks and OAuth callbacks. Change it if you add a custom domain. |
| `GENERIC_TIMEZONE` | n8n | UTC | Time zone for schedules, for example Europe/Berlin or America/New_York. |
| `DB_POSTGRESDB_HOST` | n8n | - | Private address of the Postgres service. |
| `DB_POSTGRESDB_PORT` | n8n | 5432 | Postgres port. |
| `DB_POSTGRESDB_USER` | n8n | (secret) | Database user, from the Postgres service. |
| `N8N_ENCRYPTION_KEY` | n8n | - | Encrypts the credentials stored in n8n. Generated for you; back it up, it cannot be recovered. |
| `N8N_LISTEN_ADDRESS` | n8n | 0.0.0.0 | Address n8n binds to. Do not change. |
| `EXECUTIONS_DATA_PRUNE` | n8n | true | Deletes old execution data so the database stays small. |
| `QUEUE_BULL_REDIS_HOST` | n8n | - | Private address of the Redis service. |
| `QUEUE_BULL_REDIS_PORT` | n8n | 6379 | Redis port. |
| `DB_POSTGRESDB_DATABASE` | n8n | - | Database name, from the Postgres service. |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | Database password, from the Postgres service. |
| `EXECUTIONS_DATA_MAX_AGE` | n8n | 168 | Hours of execution data to keep. 168 is 7 days. |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n | (secret) | Redis password, from the Redis service. |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n | true | Lets n8n reach Redis over Railway's IPv6 private network. Do not change. |
| `N8N_DEFAULT_BINARY_DATA_MODE` | n8n | database | Stores binary data in Postgres so every worker can read it. |
| `N8N_COMMUNITY_PACKAGES_ALLOW_TOOL_USAGE` | n8n | true | Lets AI agents use community nodes as tools. |
| `TZ` | n8n Worker | UTC | System time zone of the container. |
| `DB_TYPE` | n8n Worker | postgresdb | Database type. Uses the Postgres service of this template. |
| `EXECUTIONS_MODE` | n8n Worker | queue | Runs executions on workers through Redis. Do not change. |
| `GENERIC_TIMEZONE` | n8n Worker | UTC | Time zone for schedules, for example Europe/Berlin or America/New_York. |
| `DB_POSTGRESDB_HOST` | n8n Worker | - | Private address of the Postgres service. |
| `DB_POSTGRESDB_PORT` | n8n Worker | 5432 | Postgres port. |
| `DB_POSTGRESDB_USER` | n8n Worker | (secret) | Database user, from the Postgres service. |
| `N8N_ENCRYPTION_KEY` | n8n Worker | - | Shared with the main n8n service. Do not change. |
| `EXECUTIONS_DATA_PRUNE` | n8n Worker | true | Deletes old execution data so the database stays small. |
| `QUEUE_BULL_REDIS_HOST` | n8n Worker | - | Private address of the Redis service. |
| `QUEUE_BULL_REDIS_PORT` | n8n Worker | 6379 | Redis port. |
| `DB_POSTGRESDB_DATABASE` | n8n Worker | - | Database name, from the Postgres service. |
| `DB_POSTGRESDB_PASSWORD` | n8n Worker | (secret) | Database password, from the Postgres service. |
| `N8N_WORKER_CONCURRENCY` | n8n Worker | 10 | Jobs each worker runs at the same time. |
| `EXECUTIONS_DATA_MAX_AGE` | n8n Worker | 168 | Hours of execution data to keep. 168 is 7 days. |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n Worker | (secret) | Redis password, from the Redis service. |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n Worker | true | Serves /healthz on the worker. |
| `QUEUE_BULL_REDIS_DUALSTACK` | n8n Worker | true | Lets n8n reach Redis over Railway's IPv6 private network. Do not change. |
| `N8N_DEFAULT_BINARY_DATA_MODE` | n8n Worker | database | Stores binary data in Postgres so every worker can read it. |
| `REDIS_PASSWORD` | Redis | (secret) | Password of the job queue. Generated for you. |
| `POSTGRES_DB` | Postgres | n8n | Database name for n8n. |
| `POSTGRES_USER` | Postgres | (secret) | Database user for n8n. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. Generated for you. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.n8n`
- **Start command:** `sh -c 'exec tini -- /docker-entrypoint.sh worker --concurrency=${N8N_WORKER_CONCURRENCY:-10}'`
- **Start command:** `sh -c 'exec redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --bind "* -::*" --protected-mode no'`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-with-workers-queue-mode-postgres-red)
