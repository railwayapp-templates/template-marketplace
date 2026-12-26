# Deploy n8n on Railway

n8n 3 (n 8 n) in queue mode: workers, webhooks, Python Code, pgvector

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-queue)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-queue?utm_medium=integration&utm_source=button&utm_campaign=n8n-queue)

[n8n](https://github.com/n8n-io/n8n) is the workflow automation platform: connect 400+ services, build AI agents, and automate anything from webhooks to scheduled jobs. This template runs **n8n 3.7.6** in **queue mode**, n8n's production architecture. It has a separate editor, worker, webhook processor and task runner, so a heavy workflow or a redeploy never takes the rest down.

- **n8n 3**, the current major: the editor, worker, webhook processor and runner always run the same version.
- **Python and JavaScript Code nodes** run in their own task-runner service, n8n's recommended setup. The stock n8n image has no Python.
- **Webhooks keep answering while you redeploy the editor**: production webhooks go to a dedicated webhook processor.
- **pgvector is already enabled** in Postgres, so the AI Agent and vector store nodes need no extra database.
- **Nothing to wire by hand**: every key, password and URL is generated and connected over Railway's private network.

Six Railway services: the main instance (editor UI, API, queue producer), a worker that runs every execution, a runner that executes Code nodes for that worker, a webhook processor, PostgreSQL 16 with pgvector, and Redis as the queue. In n8n 3 every execution, manual runs from the editor included, goes through the queue to the worker, so the editor stays responsive. Binary data (files, images, PDFs) is stored in Postgres, the queue-mode default, so every service sees the same files without a shared disk. The queue connection sets `QUEUE_BULL_REDIS_DUALSTACK=true`. BullMQ's ioredis defaults to IPv4 while Railway's private DNS is IPv6-only, and that mismatch is the most common way self-built n8n queue setups break here. Redis runs append-only on a volume, so queued executions survive restarts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| main | [two-workspaces/n8n-queue](https://github.com/two-workspaces/n8n-queue) (root: /main) | Web service |
| redis | [two-workspaces/n8n-queue](https://github.com/two-workspaces/n8n-queue) (root: /redis) | Database |
| postgres | [two-workspaces/n8n-queue](https://github.com/two-workspaces/n8n-queue) (root: /postgres) | Database |
| worker | [two-workspaces/n8n-queue](https://github.com/two-workspaces/n8n-queue) (root: /worker) | Worker |
| runner | [two-workspaces/n8n-queue](https://github.com/two-workspaces/n8n-queue) (root: /runner) | Worker |
| webhook | [two-workspaces/n8n-queue](https://github.com/two-workspaces/n8n-queue) (root: /webhook) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | main | 5678 | n8n's listen port. Must stay 5678 — Railway would otherwise inject 8080 and break routing. |
| `N8N_HOST` | main | - | Public hostname of this n8n instance. Wired automatically — don't change. |
| `WEBHOOK_URL` | main | - | Public URL used for production webhooks — points at the dedicated webhook service so webhooks survive editor redeploys. |
| `DB_POSTGRESDB_HOST` | main | - | Postgres private hostname. Wired automatically — don't change. |
| `N8N_ENCRYPTION_KEY` | main | - | Encrypts credentials stored by n8n. Must be identical on every n8n service; losing it orphans saved credentials. |
| `N8N_EDITOR_BASE_URL` | main | - | Public URL of the n8n editor. Wired automatically — don't change. |
| `QUEUE_BULL_REDIS_HOST` | main | - | Redis private hostname for the Bull queue. Wired automatically — don't change. |
| `DB_POSTGRESDB_PASSWORD` | main | (secret) | Postgres password, shared from the postgres service. Wired automatically — don't change. |
| `QUEUE_BULL_REDIS_PASSWORD` | main | (secret) | Redis password for the Bull queue. Wired automatically — don't change. |
| `REDIS_PASSWORD` | redis | (secret) | Auto-generated Redis password. |
| `POSTGRES_PASSWORD` | postgres | (secret) | Auto-generated database password. |
| `PORT` | worker | 5678 | Health-endpoint port for Railway's healthcheck. Must stay 5678. |
| `N8N_RUNNERS_MODE` | worker | external | Runs Code nodes in the runner service. Set to internal only if you delete the runner (JavaScript then runs in the worker; Python stops working). |
| `DB_POSTGRESDB_HOST` | worker | - | Postgres private hostname. Wired automatically — don't change. |
| `N8N_ENCRYPTION_KEY` | worker | - | Encrypts credentials stored by n8n. Must be identical on every n8n service; losing it orphans saved credentials. |
| `QUEUE_BULL_REDIS_HOST` | worker | - | Redis private hostname for the Bull queue. Wired automatically — don't change. |
| `DB_POSTGRESDB_PASSWORD` | worker | (secret) | Postgres password, shared from the postgres service. Wired automatically — don't change. |
| `N8N_RUNNERS_AUTH_TOKEN` | worker | (secret) | Shared secret the runner uses to connect to this worker's task broker. Generated; the runner reads it from here. |
| `QUEUE_BULL_REDIS_PASSWORD` | worker | (secret) | Redis password for the Bull queue. Wired automatically — don't change. |
| `N8N_RUNNERS_AUTH_TOKEN` | runner | (secret) | The worker's task broker token. Wired automatically, don't change. |
| `N8N_RUNNERS_TASK_BROKER_URI` | runner | - | The worker's task broker on the private network. Wired automatically, don't change. |
| `PORT` | webhook | 5678 | n8n's listen port. Must stay 5678. |
| `WEBHOOK_URL` | webhook | - | This service's own public URL. Wired automatically — don't change. |
| `DB_POSTGRESDB_HOST` | webhook | - | Postgres private hostname. Wired automatically — don't change. |
| `N8N_ENCRYPTION_KEY` | webhook | - | Encrypts credentials stored by n8n. Must be identical on every n8n service; losing it orphans saved credentials. |
| `QUEUE_BULL_REDIS_HOST` | webhook | - | Redis private hostname for the Bull queue. Wired automatically — don't change. |
| `DB_POSTGRESDB_PASSWORD` | webhook | (secret) | Postgres password, shared from the postgres service. Wired automatically — don't change. |
| `QUEUE_BULL_REDIS_PASSWORD` | webhook | (secret) | Redis password for the Bull queue. Wired automatically — don't change. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.n8n`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/n8n-queue)
