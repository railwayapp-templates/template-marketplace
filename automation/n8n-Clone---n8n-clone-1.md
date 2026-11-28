# Deploy n8n (Clone) on Railway

n8n Queue: workers+webhooks+pgvector+Redis IPv6. LATAM/WhatsApp/CRM

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-clone-1)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-clone-1?utm_medium=integration&utm_source=button&utm_campaign=n8n-queue-es)

**ES + EN.** n8n en **Queue Mode** para producción: main + workers + webhooks + Postgres **pgvector** + Redis.

Ideal para automatizaciones **LATAM** (WhatsApp, CRM, cobranza, e-commerce) y equipos que necesitan escalar sin tirar webhooks al redeployar el editor.

Cinco servicios en Railway:

| Service | Role | Public |
|---------|------|--------|
| **main** | Editor UI + API + productor de cola | Yes |
| **worker** | Ejecuta workflows (escalable) | No |
| **webhook** | Webhooks de producción | Yes |
| **postgres** | `pgvector/pgvector:pg16` | No |
| **redis** | Bull queue con password + AOF | No |

**Punto de venta / selling point:** `QUEUE_BULL_REDIS_DUALSTACK=true`. BullMQ/ioredis asume IPv4; el DNS privado de Railway es IPv6. Sin dual-stack, el queue mode suele romperse en Railway.

- Primer login en **main** crea el **owner** (no hay admin seed).
- `WEBHOOK_URL` apunta al dominio de **webhook**, no al de main.
- Escala throughput subiendo réplicas de **worker**.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| webhook | [two-workspaces/n8n-queue](https://github.com/two-workspaces/n8n-queue) (root: /webhook) | Web service |
| redis | [two-workspaces/n8n-queue](https://github.com/two-workspaces/n8n-queue) (root: /redis) | Database |
| main | [two-workspaces/n8n-queue](https://github.com/two-workspaces/n8n-queue) (root: /main) | Web service |
| postgres | [two-workspaces/n8n-queue](https://github.com/two-workspaces/n8n-queue) (root: /postgres) | Database |
| worker | [two-workspaces/n8n-queue](https://github.com/two-workspaces/n8n-queue) (root: /worker) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | webhook | 5678 | n8n's listen port. Must stay 5678. |
| `WEBHOOK_URL` | webhook | - | This service's own public URL. Wired automatically — don't change. |
| `DB_POSTGRESDB_HOST` | webhook | - | Postgres private hostname. Wired automatically — don't change. |
| `N8N_ENCRYPTION_KEY` | webhook | - | Encrypts credentials stored by n8n. Must be identical on every n8n service; losing it orphans saved credentials. |
| `QUEUE_BULL_REDIS_HOST` | webhook | - | Redis private hostname for the Bull queue. Wired automatically — don't change. |
| `DB_POSTGRESDB_PASSWORD` | webhook | (secret) | Postgres password, shared from the postgres service. Wired automatically — don't change. |
| `QUEUE_BULL_REDIS_PASSWORD` | webhook | (secret) | Redis password for the Bull queue. Wired automatically — don't change. |
| `REDIS_PASSWORD` | redis | (secret) | Auto-generated Redis password. |
| `PORT` | main | 5678 | n8n's listen port. Must stay 5678 — Railway would otherwise inject 8080 and break routing. |
| `N8N_HOST` | main | - | Public hostname of this n8n instance. Wired automatically — don't change. |
| `WEBHOOK_URL` | main | - | Public URL used for production webhooks — points at the dedicated webhook service so webhooks survive editor redeploys. |
| `DB_POSTGRESDB_HOST` | main | - | Postgres private hostname. Wired automatically — don't change. |
| `N8N_ENCRYPTION_KEY` | main | - | Encrypts credentials stored by n8n. Must be identical on every n8n service; losing it orphans saved credentials. |
| `N8N_EDITOR_BASE_URL` | main | - | Public URL of the n8n editor. Wired automatically — don't change. |
| `QUEUE_BULL_REDIS_HOST` | main | - | Redis private hostname for the Bull queue. Wired automatically — don't change. |
| `DB_POSTGRESDB_PASSWORD` | main | (secret) | Postgres password, shared from the postgres service. Wired automatically — don't change. |
| `QUEUE_BULL_REDIS_PASSWORD` | main | (secret) | Redis password for the Bull queue. Wired automatically — don't change. |
| `POSTGRES_PASSWORD` | postgres | (secret) | Auto-generated database password. |
| `PORT` | worker | 5678 | Health-endpoint port for Railway's healthcheck. Must stay 5678. |
| `DB_POSTGRESDB_HOST` | worker | - | Postgres private hostname. Wired automatically — don't change. |
| `N8N_ENCRYPTION_KEY` | worker | - | Encrypts credentials stored by n8n. Must be identical on every n8n service; losing it orphans saved credentials. |
| `QUEUE_BULL_REDIS_HOST` | worker | - | Redis private hostname for the Bull queue. Wired automatically — don't change. |
| `DB_POSTGRESDB_PASSWORD` | worker | (secret) | Postgres password, shared from the postgres service. Wired automatically — don't change. |
| `QUEUE_BULL_REDIS_PASSWORD` | worker | (secret) | Redis password for the Bull queue. Wired automatically — don't change. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/home/node/.n8n`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/n8n-clone-1)
