# Deploy Postiz + n8n: Social Media Scheduler with Automation on Railway

Plan social posts in Postiz and automate them with n8n. No Elasticsearch.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postiz-n8n)

## About

![Postiz logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/postiz.png)

This template puts a social media scheduler and an automation tool in one Railway project. **Postiz** is the open source app where you plan, write and schedule posts for many social networks. **n8n** connects it to everything else, so a new blog article, product or spreadsheet row can become a scheduled post. Both share one PostgreSQL server, and the scheduling engine runs without Elasticsearch, which many other Postiz setups need. Versions are pinned: Postiz v2.31.0, n8n 3.7.5 and Temporal 1.29.7. In our tests the whole project used about 3.5 GB of memory while idle, so plan for that in your Railway budget.

---

**One calendar for all channels.** Write once, adjust the text per network and see the whole month.

**Automation built in.** n8n calls the Postiz API to list channels, upload images and schedule posts.

**Your own accounts.** You connect Postiz with your own developer apps, so no third party sits in between.

**Private by design.** The databases, Redis and Temporal have no public address.

**Closed after you join.** The first person to register becomes the owner, and then registration closes.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Temporal | `temporalio/auto-setup:1.29.7` | Worker |
| Postgres | `postgres:17.7-alpine` | Database |
| Postiz | `ghcr.io/gitroomhq/postiz-app:v2.31.0` | Web service |
| n8n | `n8nio/n8n:3.7.5` | Web service |
| Redis | `redis:8.2.13-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DB` | Temporal | postgres12 | Type of database Temporal uses. |
| `DB_PORT` | Temporal | 5432 | Port of the database. |
| `ENABLE_ES` | Temporal | false | false means no Elasticsearch is needed. |
| `LOG_LEVEL` | Temporal | warn | How much Temporal writes to the logs. |
| `POSTGRES_PWD` | Temporal | - | Database password, taken from Postgres. |
| `POSTGRES_USER` | Temporal | (secret) | Database user, taken from Postgres. |
| `POSTGRES_SEEDS` | Temporal | - | Private address of Postgres. |
| `SKIP_DB_CREATE` | Temporal | true | true because Postgres already creates the databases. |
| `DEFAULT_NAMESPACE` | Temporal | default | Workspace name inside Temporal that Postiz uses. |
| `NUM_HISTORY_SHARDS` | Temporal | 4 | Internal size setting. Do not change it after the first start. |
| `DEFAULT_NAMESPACE_RETENTION` | Temporal | 72h | How long finished jobs are kept. |
| `SKIP_ADD_CUSTOM_SEARCH_ATTRIBUTES` | Temporal | true | true skips sample search fields that Postiz does not use. |
| `POSTGRES_DB` | Postgres | postiz | Database for Postiz. Databases for n8n and Temporal are added on first start. |
| `POSTGRES_USER` | Postgres | (secret) | Database user name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. Generated for you. |
| `PORT` | Postiz | 5000 | Port of the app. Railway's health check uses it too. |
| `MAIN_URL` | Postiz | - | Public address of Postiz. Change it if you add a custom domain. |
| `API_LIMIT` | Postiz | 90 | Public API requests allowed per hour. |
| `REDIS_URL` | Postiz | - | Private address of Redis. |
| `IS_GENERAL` | Postiz | true | Required for self-hosting. Keep true. |
| `JWT_SECRET` | Postiz | (secret) | Signs logins. Generated for you. Do not change it later. |
| `DATABASE_URL` | Postiz | - | Private address of the Postiz database. |
| `FRONTEND_URL` | Postiz | - | Public address of the website. Same value as MAIN_URL. |
| `NX_ADD_PLUGINS` | Postiz | false | Internal build setting. Keep false. |
| `STORAGE_PROVIDER` | Postiz | local | local stores media on the volume. Use cloudflare for Cloudflare R2. |
| `TEMPORAL_ADDRESS` | Postiz | - | Private address of Temporal. |
| `UPLOAD_DIRECTORY` | Postiz | /uploads | Folder on the volume for uploaded media. |
| `TEMPORAL_NAMESPACE` | Postiz | default | Workspace name used in Temporal. |
| `BACKEND_INTERNAL_URL` | Postiz | http://localhost:3000 | Address of the API inside the container. Leave as is. |
| `DISABLE_REGISTRATION` | Postiz | true | true closes sign-up after the first account is created. |
| `NEXT_PUBLIC_BACKEND_URL` | Postiz | - | Public address of the API: your domain followed by /api. |
| `NEXT_PUBLIC_UPLOAD_DIRECTORY` | Postiz | /uploads | Public path of uploaded media. |
| `PORT` | n8n | 5678 | Port Railway uses to reach n8n. |
| `DB_TYPE` | n8n | postgresdb | Database type n8n uses. |
| `N8N_PORT` | n8n | 5678 | Port n8n listens on. Same value as PORT. |
| `WEBHOOK_URL` | n8n | - | Public address for webhooks. Change it if you add a custom domain. |
| `N8N_PROXY_HOPS` | n8n | 1 | Number of proxies in front of n8n. 1 is right for Railway. |
| `POSTIZ_API_URL` | n8n | - | Postiz address to enter as the host in the n8n Postiz credential. |
| `DB_POSTGRESDB_HOST` | n8n | - | Private address of Postgres. |
| `DB_POSTGRESDB_PORT` | n8n | 5432 | Port of Postgres. |
| `DB_POSTGRESDB_USER` | n8n | (secret) | Database user, taken from Postgres. |
| `N8N_ENCRYPTION_KEY` | n8n | - | Encrypts saved credentials. Generated for you. Keep a copy. |
| `N8N_EDITOR_BASE_URL` | n8n | - | Public address of the editor. |
| `EXECUTIONS_DATA_PRUNE` | n8n | true | true deletes old run history. |
| `DB_POSTGRESDB_DATABASE` | n8n | n8n | Database for n8n. |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | Database password, taken from Postgres. |
| `EXECUTIONS_DATA_MAX_AGE` | n8n | 336 | Hours to keep run history. 336 is 14 days. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. Generated for you. |

## Configuration

- **Start command:** `/bin/sh -c "echo 'CREATE DATABASE n8n; CREATE DATABASE temporal; CREATE DATABASE temporal_visibility;' > /docker-entrypoint-initdb.d/apps.sql && exec docker-entrypoint.sh postgres"`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "unset PORT; nginx && exec pnpm run pm2"`
- **Healthcheck:** `/api/auth/attribution`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/uploads`
- **Healthcheck:** `/healthz`
- **Volume:** `/home/node/.n8n`
- **Start command:** `/bin/sh -c "chown redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --maxmemory-policy noeviction --dir /data"`
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/postiz-n8n)
