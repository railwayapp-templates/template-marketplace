# Deploy Next.js + FastAPI Full-Stack Starter on Railway

Monorepo starter with worker, Redis & Postgres. Works instantly.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nextjs-fastapi-full-stack-starter)

## About

Deploy a production-style full-stack monorepo starter with **Next.js**, **FastAPI**, **PostgreSQL**, **Redis**, and a **background worker**. Includes a real end-to-end async flow out of the box: create a record in the UI and watch it move from `pending` → `processing` → `completed` automatically.

This template is a production-inspired starter scaffold designed to help you launch real applications faster.

It includes:

* **web** → Next.js frontend
* **api** → FastAPI backend
* **worker** → background processing service
* **postgres** → persistent relational database
* **redis** → cache and async queue

The application deploys empty by default, but the full flow works immediately.

Create a record from the UI and the worker will process it automatically in the background.

This demonstrates a real-world architecture from day one without requiring you to rebuild the foundation later.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| api | [acewebs/fastapi-nextjs-fullstack-starter](https://github.com/acewebs/fastapi-nextjs-fullstack-starter) (root: api/) | Worker |
| redis | `redis:8.2.1` | Database |
| worker | [acewebs/fastapi-nextjs-fullstack-starter](https://github.com/acewebs/fastapi-nextjs-fullstack-starter) (root: worker) | Worker |
| web | [acewebs/fastapi-nextjs-fullstack-starter](https://github.com/acewebs/fastapi-nextjs-fullstack-starter) (root: web) | Web service |
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `HOST` | api | 0.0.0.0 | Interface uvicorn binds. Must stay 0.0.0.0 or Railway cannot reach the container. |
| `PORT` | api | 8000 | Port uvicorn binds. web's BACKEND_URL follows this, so it is safe to change. |
| `APP_ENV` | api | production | production turns off SQLAlchemy echo. Also shown on the Settings page. |
| `APP_NAME` | api | starter-api | Shown on the Settings page and in the startup log line. |
| `LOG_LEVEL` | api | info | Python log level. Use warning to quieten a busy deployment. |
| `REDIS_URL` | api | - | Job queue. Must be the same Redis the worker points at. |
| `SECRET_KEY` | api | (secret) | Generated per deploy, reserved for signing when you add auth. Nothing reads it yet. |
| `DATABASE_URL` | api | - | Needs an async driver. A plain postgresql:// URL is rewritten to asyncpg automatically. |
| `REDISHOST` | redis | - | Private hostname of this Redis. IPv6 only, reachable from other services in the project. |
| `REDISPORT` | redis | 6379 | Port Redis listens on inside the private network. Not the public TCP proxy port. |
| `REDISUSER` | redis | default | Redis ACL username. Redis 6+ requires one; default is the built-in account. |
| `REDIS_URL` | redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | redis | (secret) | Alias of REDIS_PASSWORD, for clients that expect this spelling. |
| `REDIS_PASSWORD` | redis | (secret) | Generated once per deploy. The start command passes it to redis-server via --requirepass. |
| `REDIS_PUBLIC_URL` | redis | - | Connection string for connecting to redis externally. Resolves to nothing if the TCP proxy is removed. |
| `APP_ENV` | worker | production | Only labels the worker's startup log line. The worker never echoes SQL. |
| `LOG_LEVEL` | worker | info | Python log level, including arq's job start and finish lines. Use warning to quieten it. |
| `REDIS_URL` | worker | - | The queue this worker consumes. Must match api's exactly or jobs land where nothing is listening. |
| `DATABASE_URL` | worker | - | Where the worker writes job status. Must match api's exactly. |
| `PORT` | web | 8080 | Port Next.js binds. Must match this service's HTTP proxy target port. |
| `BACKEND_URL` | web | - | Private address of the api service. Follows api's PORT so the two cannot drift apart |
| `POSTGRES_DB` | postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Healthcheck:** `/health`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, Python, Shell, CSS, Dockerfile, Mako, JavaScript

[View on Railway →](https://railway.com/deploy/nextjs-fastapi-full-stack-starter)
