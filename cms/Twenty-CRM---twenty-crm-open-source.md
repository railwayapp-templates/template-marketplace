# Deploy Twenty CRM on Railway

Open-source Twenty CRM with worker, Postgres, Redis and file storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/twenty-crm-open-source)

## About

![Twenty logo](https://cdn.jsdelivr.net/gh/selfhst/icons/png/twenty.png)

Twenty is the open-source CRM that more than **60,000 developers have starred on GitHub**. It looks and feels like a modern productivity app: a fast table and Kanban interface for companies, people and opportunities, custom objects and fields, workflows, email and calendar sync, and an API for everything. This template deploys the full production layout Twenty recommends, with a server, a separate background worker, PostgreSQL, Redis and S3-compatible file storage on a Railway Bucket. Everything is connected and configured, so you open your domain and create a workspace. Hosted CRMs bill per user. Here you pay about $15–25/month for the infrastructure and add as many users as you like.

---

Running Twenty yourself is straightforward once the moving parts are in place. The tricky part is that it fails quietly when they aren't.

**Two processes, one image.** The `twentycrm/twenty` image runs either the server or the worker. The server handles the UI and APIs, applies migrations and registers cron jobs. The worker processes the queue. This template sets `DISABLE_DB_MIGRATIONS` and `DISABLE_CRON_JOBS_REGISTRATION` to `true` on the worker, so only one process changes the schema or schedules jobs.

**A queue that actually drains.** Redis carries every background job. Without a worker reading from it, imports, syncs and workflows pile up and never finish. Both are included and wired over Railway's private network.

**Matching secrets and URLs.** `APP_SECRET` is generated once on the server and referenced by the worker. `SERVER_URL` is built from the Twenty public domain. A mismatch in either causes failed logins or a sign-in redirect loop.

**Uploads that persist.** Files go to the Railway Bucket by default, so they survive redeploys and don't fill a container disk. A volume is also attached to the Twenty service if you switch `STORAGE_TYPE` to `local`.

Typical cost: **~$15–25/month** on Railway for a small team, mostly RAM for the server and worker (about 0.5 GB each at idle). Twenty's core is AGPL-3.0, with some enterprise-only features under a commercial licence.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Twenty | `twentycrm/twenty:latest` | Database |
| Redis | `redis:8.2` | Database |
| Twenty Worker | `twentycrm/twenty:latest` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Twenty | - | Port Twenty listens on, copied from NODE_PORT on this service. |
| `NODE_PORT` | Twenty | 3000 | NODE_PORT |
| `REDIS_URL` | Twenty | - | Redis connection string from the Redis service, filled in automatically over the private network. |
| `APP_SECRET` | Twenty | (secret) | APP_SECRET |
| `SERVER_URL` | Twenty | - | SERVER_URL |
| `STORAGE_TYPE` | Twenty | s3 | STORAGE_TYPE |
| `PG_DATABASE_URL` | Twenty | - | PG_DATABASE_URL |
| `STORAGE_S3_NAME` | Twenty | - | STORAGE_S3_NAME |
| `STORAGE_S3_REGION` | Twenty | - | STORAGE_S3_REGION |
| `STORAGE_LOCAL_PATH` | Twenty | data | STORAGE_LOCAL_PATH |
| `STORAGE_S3_ENDPOINT` | Twenty | - | STORAGE_S3_ENDPOINT |
| `DISABLE_DB_MIGRATIONS` | Twenty | false | DISABLE_DB_MIGRATIONS |
| `STORAGE_S3_ACCESS_KEY_ID` | Twenty | - | STORAGE_S3_ACCESS_KEY_ID |
| `STORAGE_S3_SECRET_ACCESS_KEY` | Twenty | (secret) | STORAGE_S3_SECRET_ACCESS_KEY |
| `DISABLE_CRON_JOBS_REGISTRATION` | Twenty | false | DISABLE_CRON_JOBS_REGISTRATION |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Twenty | true | Lets this Alpine-based image resolve .railway.internal addresses. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |
| `REDIS_URL` | Twenty Worker | - | Redis connection string from the Redis service, filled in automatically over the private network. |
| `APP_SECRET` | Twenty Worker | (secret) | APP_SECRET |
| `SERVER_URL` | Twenty Worker | - | SERVER_URL |
| `STORAGE_TYPE` | Twenty Worker | - | STORAGE_TYPE |
| `PG_DATABASE_URL` | Twenty Worker | - | PG_DATABASE_URL |
| `STORAGE_S3_NAME` | Twenty Worker | - | STORAGE_S3_NAME |
| `STORAGE_S3_REGION` | Twenty Worker | - | STORAGE_S3_REGION |
| `STORAGE_LOCAL_PATH` | Twenty Worker | - | STORAGE_LOCAL_PATH |
| `STORAGE_S3_ENDPOINT` | Twenty Worker | - | STORAGE_S3_ENDPOINT |
| `DISABLE_DB_MIGRATIONS` | Twenty Worker | true | DISABLE_DB_MIGRATIONS |
| `STORAGE_S3_ACCESS_KEY_ID` | Twenty Worker | - | STORAGE_S3_ACCESS_KEY_ID |
| `STORAGE_S3_SECRET_ACCESS_KEY` | Twenty Worker | (secret) | STORAGE_S3_SECRET_ACCESS_KEY |
| `DISABLE_CRON_JOBS_REGISTRATION` | Twenty Worker | true | DISABLE_CRON_JOBS_REGISTRATION |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Twenty Worker | true | Lets the worker resolve .railway.internal addresses for the database and Redis. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Volume:** `/app/packages/twenty/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/twenty-crm-open-source)
