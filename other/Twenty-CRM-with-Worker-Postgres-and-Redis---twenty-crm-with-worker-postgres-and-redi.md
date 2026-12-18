# Deploy Twenty CRM with Worker, Postgres and Redis on Railway

Twenty open-source CRM with background worker, Postgres and Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/twenty-crm-with-worker-postgres-and-redi)

## About

Twenty is an open-source CRM and a modern alternative to Salesforce, with customizable objects, kanban and table views, workflows, email and calendar sync, and a full API. This template deploys the complete self-hosted stack: the Twenty server, a separate background worker, PostgreSQL and Redis.

The template deploys four services. Twenty serves the web app and the GraphQL and REST APIs on port 3000 and runs database migrations on startup. Worker runs the same image with the worker command, so imports, workflows, webhooks and email sync are processed off the web process. PostgreSQL stores all CRM data on a persistent volume, and Redis backs the job queue and cache. The app secret is generated at deploy time and shared between server and worker, the server URL is set from the Railway domain, and uploaded files are kept on a volume. After deploying, open the public URL and create the first account, which becomes the workspace admin.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Worker | `twentycrm/twenty:v2.24.1` | Worker |
| Twenty | `twentycrm/twenty:v2.24.1` | Web service |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDIS_URL` | Worker | - | Redis connection string the worker reads jobs from. Wired to the Redis service. |
| `APP_SECRET` | Worker | (secret) | Same secret as the Twenty service, so the worker can read data the server signed. |
| `SERVER_URL` | Worker | - | Public URL of the Twenty service, used in links the worker generates. |
| `STORAGE_TYPE` | Worker | local | File storage type. Keep the same value as the Twenty service. |
| `PG_DATABASE_URL` | Worker | - | PostgreSQL connection string. Wired to the Postgres service. |
| `DISABLE_DB_MIGRATIONS` | Worker | true | Stops the worker from running database migrations; the Twenty service already runs them. |
| `DISABLE_CRON_JOBS_REGISTRATION` | Worker | true | Stops the worker from registering cron jobs; the Twenty service already does. |
| `PORT` | Twenty | 3000 | Port Railway routes public traffic to. Keep equal to NODE_PORT. |
| `NODE_PORT` | Twenty | 3000 | Port the Twenty server listens on. Leave at 3000. |
| `REDIS_URL` | Twenty | - | Redis connection string for the job queue and cache. Wired to the Redis service. |
| `APP_SECRET` | Twenty | (secret) | Generated secret that signs login tokens. Do not change it after first deploy. |
| `SERVER_URL` | Twenty | - | Public URL of your Twenty instance. Defaults to the Railway domain; set it to your custom domain if you add one. |
| `STORAGE_TYPE` | Twenty | local | Where uploaded files are stored. local uses the attached volume; set to s3 to use a bucket. |
| `PG_DATABASE_URL` | Twenty | - | PostgreSQL connection string. Wired to the Postgres service. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `yarn worker:prod`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/packages/twenty-server/.local-storage`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/twenty-crm-with-worker-postgres-and-redi)
