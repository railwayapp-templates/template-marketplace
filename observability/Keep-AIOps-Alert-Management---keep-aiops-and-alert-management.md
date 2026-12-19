# Deploy Keep — AIOps & Alert Management on Railway

Open-source AIOps & alert management platform with Postgres and Redis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/keep-aiops-and-alert-management)

## About

Keep (keephq/keep) is the open-source AIOps and alert management platform that unifies alerts from Datadog, Prometheus, Grafana, Sentry, PagerDuty, AWS CloudWatch, and 100+ monitoring tools into a single control plane with deduplication, correlation, and automated incident workflows.

Hosting Keep in production requires coordinating four components: the FastAPI backend (keep-api) running Gunicorn + Uvicorn workers and ARQ background task workers, the Next.js frontend (keep-ui), a PostgreSQL database for durable alert, incident, and secret storage, and a Redis instance for background job queues and workflow execution. This Railway template provisions all four services pre-wired over Railway's private network, pinned to Keep v0.55.0 (no :latest drift), with database-backed login (AUTH_TYPE=DB) and auto-generated secrets enabled out of the box.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| keep-ui | `us-central1-docker.pkg.dev/keephq/keep/keep-ui:0.55.0` | Web service |
| keep-api | `us-central1-docker.pkg.dev/keephq/keep/keep-api:0.55.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Private network connection URL for Redis |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for Redis clients |
| `REDIS_PASSWORD` | Redis | (secret) | Auto-generated password for authenticating with Redis |
| `POSTGRES_DB` | Postgres | railway | Default database created when PostgreSQL initializes |
| `DATABASE_URL` | Postgres | - | Private network connection URL for PostgreSQL |
| `POSTGRES_USER` | Postgres | (secret) | Superuser username for PostgreSQL |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated superuser password for PostgreSQL |
| `PORT` | keep-ui | 3000 | HTTP port for the Keep frontend server |
| `API_URL` | keep-ui | - | Backend Keep API URL used for server-side requests |
| `AUTH_TYPE` | keep-ui | DB | Authentication mode (DB for built-in login) |
| `NEXTAUTH_URL` | keep-ui | - | Public URL of the Keep frontend for NextAuth callbacks |
| `API_URL_CLIENT` | keep-ui | - | Public Keep API URL used by the browser client |
| `NEXTAUTH_SECRET` | keep-ui | (secret) | Auto-generated secret for NextAuth session signing |
| `PUSHER_DISABLED` | keep-ui | true | Disable Pusher/Soketi websockets by default |
| `PORT` | keep-api | 8080 | HTTP port for the Keep API server |
| `REDIS` | keep-api | true | Enable Redis-backed ARQ background workers |
| `AUTH_TYPE` | keep-api | admin | Initial admin username for Keep login |
| `REDIS_HOST` | keep-api | - | Private Redis hostname referenced from Redis service |
| `REDIS_PORT` | keep-api | - | Redis port referenced from Redis service (6379) |
| `KEEP_UI_URL` | keep-api | - | Public URL of the Keep frontend UI |
| `REDIS_PASSWORD` | keep-api | (secret) | Redis authentication password referenced from Redis service |
| `REDIS_USERNAME` | keep-api | (secret) | Redis username referenced from Redis service |
| `KEEP_JWT_SECRET` | keep-api | (secret) | Auto-generated secret key for signing JWT tokens |
| `PUSHER_DISABLED` | keep-api | true | Disable Pusher/Soketi websockets by default |
| `SECRET_MANAGER_TYPE` | keep-api | (secret) | Store encrypted provider secrets inside PostgreSQL |
| `KEEP_DEFAULT_PASSWORD` | keep-api | (secret) | Auto-generated initial admin password for Keep login |
| `KEEP_DEFAULT_USERNAME` | keep-api | (secret) | Initial admin username for Keep login |
| `DATABASE_CONNECTION_STRING` | keep-api | - | PostgreSQL connection URL referenced from Postgres service |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/healthcheck`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/keep-aiops-and-alert-management)
