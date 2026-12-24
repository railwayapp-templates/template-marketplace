# Deploy Twenty CRM + n8n on Railway

Twenty CRM and n8n in one project, sharing Postgres, with file storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/twenty-crm-n8n)

## About

![Twenty logo](https://github.com/twentyhq.png)

This template runs **Twenty**, the open source CRM with about 62,000 GitHub stars, next to **n8n**, the workflow automation tool, in one Railway project. Twenty keeps your people, companies, deals and tasks. n8n reacts when a record changes and connects the CRM to email, forms, chat, spreadsheets and AI models. Both use the same PostgreSQL server with a separate database each, and n8n reaches Twenty over Railway's private network. The versions are pinned: Twenty v2.75.0 and n8n 3.7.5. Expect roughly $30 to $45 a month on Railway for light use (approximate), with no per-seat fee. HubSpot Sales Hub Professional lists at $90 per seat per month, billed annually (approximate).

---

**A CRM you can shape.** Add your own objects and fields, build table and board views, and link records without writing code.

**An API for every object.** Twenty offers REST and GraphQL APIs, including for objects you create yourself, so n8n can read and write anything in the CRM.

**Automation outside the CRM.** Twenty has built-in workflows. n8n adds hundreds of integrations, code steps and AI agents for work that crosses several tools.

**Files kept safely.** Uploads go to a storage bucket, so they survive redeploys and both Twenty services can read them.

**Separate data.** The CRM and n8n never share tables, so you can back up or move either one alone.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n | `n8nio/n8n:3.7.5` | Web service |
| Twenty | `twentycrm/twenty:v2.75.0` | Web service |
| Redis | `redis:8.2.13-alpine` | Database |
| Postgres | `postgres:16.11-alpine` | Database |
| Twenty Worker | `twentycrm/twenty:v2.75.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | n8n | 5678 | Port Railway sends web traffic to. Keep it equal to N8N_PORT. |
| `DB_TYPE` | n8n | postgresdb | Database type for n8n. Workflows and logs are kept in PostgreSQL. |
| `N8N_PORT` | n8n | 5678 | Port the n8n editor and webhooks listen on. |
| `WEBHOOK_URL` | n8n | - | Public address used in webhook URLs. Paste these URLs into Twenty webhooks. |
| `N8N_PROXY_HOPS` | n8n | 1 | Number of proxies in front of n8n. Railway uses one. |
| `TWENTY_API_URL` | n8n | - | Private address of Twenty. Type this address into n8n HTTP requests; workflows cannot read it. |
| `DB_POSTGRESDB_HOST` | n8n | - | Private address of the Postgres service. |
| `DB_POSTGRESDB_PORT` | n8n | 5432 | PostgreSQL port. |
| `DB_POSTGRESDB_USER` | n8n | (secret) | PostgreSQL user. Copied from the Postgres service. |
| `N8N_ENCRYPTION_KEY` | n8n | - | Encrypts saved credentials. Generated for you; keep it unchanged or credentials are lost. |
| `N8N_EDITOR_BASE_URL` | n8n | - | Public address of the n8n editor. Change it if you add a custom domain. |
| `EXECUTIONS_DATA_PRUNE` | n8n | true | Deletes old workflow run logs so the database stays small. |
| `DB_POSTGRESDB_DATABASE` | n8n | n8n | Database for n8n, separate from the CRM database. |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | PostgreSQL password. Copied from the Postgres service. |
| `EXECUTIONS_DATA_MAX_AGE` | n8n | 336 | Hours to keep workflow run logs. 336 is 14 days. |
| `PORT` | Twenty | 3000 | Port Railway sends web traffic to. Keep it equal to NODE_PORT. |
| `NODE_PORT` | Twenty | 3000 | Port the Twenty server listens on. |
| `REDIS_URL` | Twenty | - | Redis connection string used for the cache and job queues. Filled in from the Redis service. |
| `APP_SECRET` | Twenty | (secret) | Signs login sessions and tokens. Generated for you; changing it signs everyone out. |
| `SERVER_URL` | Twenty | - | Public address of the CRM. Change it if you add a custom domain. |
| `STORAGE_TYPE` | Twenty | s3 | Where uploaded files are kept. s3 stores them in the Railway bucket named Files. |
| `ENCRYPTION_KEY` | Twenty | - | Encrypts connected-account credentials in the database. Generated for you; keep it unchanged. |
| `PG_DATABASE_URL` | Twenty | - | PostgreSQL connection string for the CRM database. Filled in from the Postgres service. |
| `STORAGE_S3_NAME` | Twenty | - | Name of the storage bucket. Filled in from the Files bucket. |
| `STORAGE_S3_REGION` | Twenty | - | Region of the storage bucket. Filled in from the Files bucket. |
| `STORAGE_S3_ENDPOINT` | Twenty | - | Address of the storage bucket. Filled in from the Files bucket. |
| `DISABLE_DB_MIGRATIONS` | Twenty | false | false lets the server update the database on start. Keep false here. |
| `STORAGE_S3_ACCESS_KEY_ID` | Twenty | - | Access key ID for the storage bucket. Filled in from the Files bucket. |
| `STORAGE_S3_SECRET_ACCESS_KEY` | Twenty | (secret) | Secret access key for the storage bucket. Filled in from the Files bucket. |
| `DISABLE_CRON_JOBS_REGISTRATION` | Twenty | false | false lets the server schedule background jobs. Keep false here. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. Generated for you at deploy. |
| `POSTGRES_DB` | Postgres | twenty | Database created for the CRM. A second database named n8n is created on first start. |
| `POSTGRES_USER` | Postgres | (secret) | PostgreSQL admin user shared by Twenty and n8n. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | PostgreSQL password. Generated for you at deploy. |
| `REDIS_URL` | Twenty Worker | - | Redis connection string used for the cache and job queues. Filled in from the Redis service. |
| `APP_SECRET` | Twenty Worker | (secret) | Must match the Twenty service. Copied automatically. |
| `SERVER_URL` | Twenty Worker | - | Public address of the CRM. Copied from the Twenty service. |
| `STORAGE_TYPE` | Twenty Worker | - | Where uploaded files are kept. Copied from the Twenty service. |
| `ENCRYPTION_KEY` | Twenty Worker | - | Must match the Twenty service. Copied automatically. |
| `PG_DATABASE_URL` | Twenty Worker | - | PostgreSQL connection string for the CRM database. Filled in from the Postgres service. |
| `STORAGE_S3_NAME` | Twenty Worker | - | Name of the storage bucket. Copied from the Twenty service. |
| `STORAGE_S3_REGION` | Twenty Worker | - | Region of the storage bucket. Copied from the Twenty service. |
| `STORAGE_S3_ENDPOINT` | Twenty Worker | - | Address of the storage bucket. Copied from the Twenty service. |
| `DISABLE_DB_MIGRATIONS` | Twenty Worker | true | true because the Twenty server already runs the migrations. |
| `STORAGE_S3_ACCESS_KEY_ID` | Twenty Worker | - | Access key ID for the storage bucket. Copied from the Twenty service. |
| `STORAGE_S3_SECRET_ACCESS_KEY` | Twenty Worker | (secret) | Secret access key for the storage bucket. Copied from the Twenty service. |
| `DISABLE_CRON_JOBS_REGISTRATION` | Twenty Worker | true | true because the Twenty server already schedules the jobs. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.n8n`
- **Start command:** `/bin/sh -c "chown redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --maxmemory-policy noeviction --dir /data"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "echo 'CREATE DATABASE n8n;' > /docker-entrypoint-initdb.d/n8n.sql && exec docker-entrypoint.sh postgres"`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `yarn worker:prod`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/twenty-crm-n8n)
