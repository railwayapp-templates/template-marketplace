# Deploy Twenty on Railway

Self-host Twenty CRM: a modern Salesforce alternative. [Nov'26]

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/self-hosted-twenty-crm)

## About

![Twenty logo](https://cdn.jsdelivr.net/gh/selfhst/icons/png/twenty.png)

Twenty is a modern CRM with **60,000+ GitHub stars**, built as an open alternative to Salesforce and HubSpot. It gives sales and ops teams companies, people and opportunities, Kanban pipelines, custom objects, workflows, email and calendar sync, and full REST and GraphQL APIs, in a fast, spreadsheet-like interface. This template runs the complete Twenty stack on Railway: the server, a background worker, PostgreSQL, Redis and a Railway Bucket for file uploads, all wired over the private network with one shared secret. Twenty Cloud costs $9 to $39 per user per month. Self-hosting on Railway costs about $15–25/month for the whole stack, however many teammates you add.

---

Twenty is not a single container. A working install needs four things to agree, and most broken setups get one wrong.

**The worker is mandatory.** The server answers web and API requests, but email sync, calendar sync, workflow runs and CSV imports happen in a separate worker process. Without it, the app looks fine and nothing in the background ever runs. This template deploys the worker from the same image and turns off migrations and cron registration on it, so only the server does those.

**One secret for both processes.** `APP_SECRET` signs login sessions and encrypts stored credentials such as connected mailboxes. The worker references the server's value, so they always match. If they drift apart, logins fail and connected accounts stop syncing.

**The public URL must match.** `SERVER_URL` is built from the Twenty service's public domain. If it doesn't match the address you open in your browser, sign-in redirects in a loop. That is the most common Twenty support question.

**Redis and file storage.** The job queue runs on Redis, and uploads go to the included Railway Bucket through Twenty's S3 driver, so files survive redeploys without extra setup. Switch `STORAGE_TYPE` to `local` if you'd rather keep files on the Twenty volume.

Typical cost: **~$15–25/month** on Railway for all five pieces at small-team usage. The server and worker each idle at around 0.5 GB of RAM. Twenty's core is AGPL-3.0, and a few enterprise features need a paid licence.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Twenty | `twentycrm/twenty:latest` | Database |
| Twenty Worker | `twentycrm/twenty:latest` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Twenty | - | Port Railway routes traffic to; references NODE_PORT (3000). |
| `NODE_PORT` | Twenty | 3000 | Port the Twenty server listens on. Leave it at 3000. |
| `REDIS_URL` | Twenty | - | Private Redis connection for the BullMQ job queue and cache, referenced from the Redis service. |
| `APP_SECRET` | Twenty | (secret) | Generated secret that signs sessions and encrypts stored secrets; the worker references the same value. |
| `SERVER_URL` | Twenty | - | Public HTTPS URL of Twenty; must match the domain you open, or login redirects in a loop. |
| `STORAGE_TYPE` | Twenty | s3 | Where uploads are stored: s3 (the Railway Bucket) or local (the volume). |
| `PG_DATABASE_URL` | Twenty | - | Postgres connection string for CRM data, referenced from the Postgres service. |
| `STORAGE_S3_NAME` | Twenty | - | Bucket name for uploads, referenced from the Railway Bucket. |
| `STORAGE_S3_REGION` | Twenty | - | Region of the Railway bucket that stores uploads. |
| `STORAGE_LOCAL_PATH` | Twenty | data | Folder for uploads when STORAGE_TYPE is local. |
| `STORAGE_S3_ENDPOINT` | Twenty | - | S3 endpoint of the bucket, referenced from the Railway Bucket. |
| `DISABLE_DB_MIGRATIONS` | Twenty | false | false on the server so it runs database migrations at startup. |
| `STORAGE_S3_ACCESS_KEY_ID` | Twenty | - | Access key ID of the Railway bucket, filled in automatically. |
| `STORAGE_S3_SECRET_ACCESS_KEY` | Twenty | (secret) | Secret key of the Railway bucket, filled in automatically. |
| `DISABLE_CRON_JOBS_REGISTRATION` | Twenty | false | false on the server so it registers the scheduled background jobs. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Twenty | true | Lets the Alpine-based image resolve Railway private (IPv6) hostnames. |
| `REDIS_URL` | Twenty Worker | - | Private Redis connection for the BullMQ job queue the worker consumes. |
| `APP_SECRET` | Twenty Worker | (secret) | References the server APP_SECRET; both must match or sessions and stored secrets break. |
| `SERVER_URL` | Twenty Worker | - | References the server public URL, used in links the worker sends. |
| `STORAGE_TYPE` | Twenty Worker | - | References the server storage type so the worker reads the same uploads. |
| `PG_DATABASE_URL` | Twenty Worker | - | Postgres connection string for CRM data, referenced from the Postgres service. |
| `STORAGE_S3_NAME` | Twenty Worker | - | References the server bucket name. |
| `STORAGE_S3_REGION` | Twenty Worker | - | References the server bucket region. |
| `STORAGE_LOCAL_PATH` | Twenty Worker | - | References the server local upload folder. |
| `STORAGE_S3_ENDPOINT` | Twenty Worker | - | References the server bucket endpoint. |
| `DISABLE_DB_MIGRATIONS` | Twenty Worker | true | true on the worker; only the server runs migrations. |
| `STORAGE_S3_ACCESS_KEY_ID` | Twenty Worker | - | References the server bucket access key. |
| `STORAGE_S3_SECRET_ACCESS_KEY` | Twenty Worker | (secret) | References the server bucket secret key. |
| `DISABLE_CRON_JOBS_REGISTRATION` | Twenty Worker | true | true on the worker; the server registers scheduled jobs. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Twenty Worker | true | Lets the Alpine-based image resolve Railway private (IPv6) hostnames. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |

## Configuration

- **Volume:** `/app/packages/twenty/data`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/self-hosted-twenty-crm)
