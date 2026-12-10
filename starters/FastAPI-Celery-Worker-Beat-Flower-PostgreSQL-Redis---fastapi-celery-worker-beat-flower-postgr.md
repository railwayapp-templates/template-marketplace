# Deploy FastAPI + Celery Worker + Beat + Flower + PostgreSQL + Redis on Railway

FastAPI, Celery Worker & Beat, Flower UI, Postgres & Redis (6-service).

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fastapi-celery-worker-beat-flower-postgr)

## About

FastAPI + Celery Worker + Beat + Flower + PostgreSQL + Redis is a production-ready 6-service Python backend starter built with Python 3.12, FastAPI, Celery 5, Celery Beat, Flower, SQLAlchemy 2, psycopg 3, PostgreSQL 18, and Redis 8. It deploys in one click with zero required inputs, auto-generated secrets, isolated API/Worker/Beat/Flower containers, Dead-Letter Queue routing, and OpenAPI Swagger docs.

Hosting FastAPI + Celery Worker + Beat + Flower + PostgreSQL + Redis on Railway provisions a complete asynchronous Python infrastructure stack over Railway private networking: an HTTP FastAPI service (`APP_MODE=api`), an independently scalable Celery Worker pool (`APP_MODE=worker`), a dedicated single-instance Celery Beat scheduler (`APP_MODE=beat`), a Basic-Auth-protected Flower monitoring dashboard (`APP_MODE=flower`), managed PostgreSQL 18 for persistent task audit history (`task_runs`), and managed Redis 8 as the Celery broker, result backend, and Dead-Letter Queue (`celery:dlq`). Every deployment automatically generates a unique `FLOWER_PASS` along with database and Redis credentials so you can enqueue test tasks in `/docs`, inspect periodic Beat heartbeats, and monitor live workers in Flower within 60 seconds.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| flower | [aymenkani/fastapi-celery-railway-starter](https://github.com/aymenkani/fastapi-celery-railway-starter) | Web service |
| worker | [aymenkani/fastapi-celery-railway-starter](https://github.com/aymenkani/fastapi-celery-railway-starter) | Worker |
| api | [aymenkani/fastapi-celery-railway-starter](https://github.com/aymenkani/fastapi-celery-railway-starter) | Web service |
| beat | [aymenkani/fastapi-celery-railway-starter](https://github.com/aymenkani/fastapi-celery-railway-starter) | Worker |
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | flower | 5555 | HTTP port that Flower binds to on 0.0.0.0 for Railway public domain routing. |
| `APP_MODE` | flower | flower | Sets the container runtime mode to launch the Flower real-time Celery monitoring dashboard. |
| `REDIS_URL` | flower | - | Redis connection string wired over Railway private networking so Flower can inspect live Celery workers, queues, and task states. |
| `FLOWER_PASS` | flower | - | Auto-generated 24-character secret password (minimum 12 characters) protecting the Flower monitoring dashboard via HTTP Basic Auth. |
| `FLOWER_USER` | flower | (secret) | Username required for HTTP Basic Auth when accessing the public Flower dashboard. |
| `APP_MODE` | worker | worker | Sets the container runtime mode to run the standalone Celery worker consuming the default queue. |
| `REDIS_URL` | worker | - | Redis connection string wired over Railway private networking used as the Celery broker, result backend, and Dead-Letter Queue. |
| `DATABASE_URL` | worker | - | PostgreSQL connection string wired over Railway private networking to update task_runs status, attempts, results, and errors. |
| `JOB_MAX_ATTEMPTS` | worker | 3 | Default maximum execution attempts (1–10) with exponential backoff before routing exhausted tasks to the Dead-Letter Queue. |
| `WORKER_CONCURRENCY` | worker | 4 | Number of concurrent Celery worker processes per container (1–64). Increase for I/O-bound workloads or scale horizontally with replicas. |
| `PORT` | api | 8000 | HTTP port that Uvicorn binds to on 0.0.0.0 for Railway public domain routing. |
| `APP_MODE` | api | api | Sets the container runtime mode. Keep as api to run FastAPI, OpenAPI Swagger docs (/docs), readiness probe (/health), and task endpoints (/api/v1/tasks). |
| `REDIS_URL` | api | - | Redis connection string wired over Railway private networking for Celery task enqueueing and Dead-Letter Queue inspection. |
| `DATABASE_URL` | api | - | PostgreSQL connection string wired over Railway private networking to persist task_runs audit history and idempotency keys. |
| `JOB_MAX_ATTEMPTS` | api | 3 | Default maximum execution attempts (1–10) before a failing Celery task is routed to the Dead-Letter Queue (celery:dlq). |
| `APP_MODE` | beat | beat | Sets the container runtime mode to run the single-instance Celery Beat periodic task scheduler. |
| `REDIS_URL` | beat | - | Redis connection string wired over Railway private networking for dispatching scheduled Celery Beat tasks. |
| `DATABASE_URL` | beat | - | PostgreSQL connection string wired over Railway private networking to ensure schema readiness on startup. |
| `HEARTBEAT_INTERVAL_SECONDS` | beat | 300 | Interval in seconds (30–86400) between automatic Celery Beat heartbeat tasks recorded in PostgreSQL and visible in Flower. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/fastapi-celery-worker-beat-flower-postgr)
