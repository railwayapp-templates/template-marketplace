# Deploy n8n Ecom Bundle on Railway

Self-hosted n8n with 7 pre-built Shopify automations

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-ecom-bundle)

## About

**n8n Ecom Automation** is a self-hosted **n8n** instance pre-loaded with **7 ready-to-activate Shopify workflows** — abandoned cart recovery, order notifications, low stock alerts, review requests, failed payment alerts, weekly sales reports, and VIP customer tagging. A self-hosted alternative to **Zapier** and **Make** with no per-task pricing, built specifically for ecom stores.

The core n8n platform is free and open-source under the Sustainable Use License, giving you complete flexibility without per-execution pricing. Hosting n8n Ecom Automation on Railway provisions the n8n app with all 7 ecom workflows automatically imported on first boot, plus a **persistent volume** for credentials and workflow data — so you get a fully working ecom automation suite in minutes. Railway gives every new user a $5 free trial when signing up with GitHub, enough to run n8n Ecom Automation free for about a month before committing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n-ecom | [Amritasha/n8n-ecom](https://github.com/Amritasha/n8n-ecom) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | n8n-ecom | UTC | Container timezone, kept in step with GENERIC_TIMEZONE so log timestamps match. |
| `DB_TYPE` | n8n-ecom | postgresdb | Use PostgreSQL instead of the default SQLite file, so workflows survive redeploys. |
| `N8N_HOST` | n8n-ecom | 0.0.0.0 | Interface n8n binds to. 0.0.0.0 so Railway’s proxy can reach the container. |
| `N8N_PORT` | n8n-ecom | 8080 | Timezone for Cron and Schedule triggers. Change if your workflows run on local business hours. |
| `WEBHOOK_URL` | n8n-ecom | - | Public base URL n8n puts in webhook addresses it hands to Shopify, Slack and other services. |
| `N8N_PROTOCOL` | n8n-ecom | https | Protocol n8n uses when building absolute URLs. Railway terminates TLS, so https. |
| `N8N_PROXY_HOPS` | n8n-ecom | 1 | Number of proxies in front of n8n, so visitor IPs and rate limiting read correctly behind Railway. |
| `N8N_USER_FOLDER` | n8n-ecom | /data/n8n | Where n8n keeps its config and binary data. Backed by the attached volume so it survives redeploys. |
| `GENERIC_TIMEZONE` | n8n-ecom | UTC | Timezone used by Cron and Schedule triggers. Change if your workflows run on local business hours. |
| `DB_POSTGRESDB_HOST` | n8n-ecom | - | Postgres hostname, reached over Railway’s private network so the traffic never leaves the project. |
| `DB_POSTGRESDB_PORT` | n8n-ecom | - | Port the Postgres service listens on. |
| `DB_POSTGRESDB_USER` | n8n-ecom | (secret) | Postgres username, read from the Postgres service. |
| `N8N_ENCRYPTION_KEY` | n8n-ecom | - | Encrypts saved credentials. Generated once at deploy — if it ever changes, every stored credential becomes unreadable. |
| `N8N_EDITOR_BASE_URL` | n8n-ecom | - | Public base URL of the editor, used in invite emails and links back into n8n. |
| `N8N_RUNNERS_ENABLED` | n8n-ecom | true | Run workflow Code nodes in n8n’s isolated task runner rather than in the main process. |
| `EXECUTIONS_DATA_PRUNE` | n8n-ecom | true | Delete old execution records automatically. Without this the database grows forever and so does the bill. |
| `DB_POSTGRESDB_DATABASE` | n8n-ecom | - | Name of the database n8n creates its tables in. |
| `DB_POSTGRESDB_PASSWORD` | n8n-ecom | (secret) | Postgres password, read from the Postgres service. Never set this by hand. |
| `EXECUTIONS_DATA_MAX_AGE` | n8n-ecom | 336 | Hours of execution history to keep. 336 is 14 days. Raise it if you need a longer audit trail. |
| `N8N_DEFAULT_BINARY_DATA_MODE` | n8n-ecom | filesystem | Store file attachments on the volume rather than inside Postgres, keeping the database small. |
| `EXECUTIONS_DATA_PRUNE_MAX_COUNT` | n8n-ecom | 10000 | Hard ceiling on stored execution records, whichever limit is hit first. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/n8n`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/n8n-ecom-bundle)
