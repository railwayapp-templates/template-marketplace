# Deploy Plane | Jira & Linear Alternative on Railway

Open-source Jira and Linear alternative, secure one-click setup

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/plane-1)

## About

Plane is an open-source project management tool and an alternative to Jira, Linear and Asana. Teams track work items in list, board, calendar and timeline layouts, plan sprints with cycles, group work into modules, write specs in Pages and triage requests through Intake. This template runs Plane Community Edition (AGPL-3.0), the free self-hosted edition.

Plane is not a single container. It runs a web app, a Space app for published views, an admin app, a real-time collaboration server, a Django API, a Celery worker and scheduler and its own proxy, on top of Postgres, Redis, RabbitMQ and S3-compatible storage. This template deploys the official Plane images, pinned to v1.4.2, as twelve Railway services on the private network, with only the proxy exposed. It also fixes what breaks Plane's Docker setup on Railway: your administrator is created on first boot so no visitor can claim /god-mode/, sign-ups are closed, every secret is generated, migrations run under a lock, storage stays private behind signed uploads, and Celery and RabbitMQ no longer start one process per host CPU.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Plane Worker | [jean82290/plane-railway](https://github.com/jean82290/plane-railway) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| RabbitMQ | `rabbitmq:3.13.6-management-alpine` | Database |
| Plane API | [jean82290/plane-railway](https://github.com/jean82290/plane-railway) | Worker |
| Plane Space | [jean82290/plane-railway](https://github.com/jean82290/plane-railway) | Worker |
| Redis | `redis:8.2` | Database |
| Plane Admin | [jean82290/plane-railway](https://github.com/jean82290/plane-railway) | Worker |
| Plane Web | [jean82290/plane-railway](https://github.com/jean82290/plane-railway) | Worker |
| Plane | [jean82290/plane-railway](https://github.com/jean82290/plane-railway) | Web service |
| Plane Live | [jean82290/plane-railway](https://github.com/jean82290/plane-railway) | Worker |
| Storage | [jean82290/plane-railway](https://github.com/jean82290/plane-railway) | Database |
| Plane Beat | [jean82290/plane-railway](https://github.com/jean82290/plane-railway) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `WEB_URL` | Plane Worker | - | Shared with Plane API; leave as is. |
| `AMQP_URL` | Plane Worker | - | Shared with Plane API; leave as is. |
| `REDIS_URL` | Plane Worker | - | Shared with Plane API; leave as is. |
| `USE_MINIO` | Plane Worker | - | Shared with Plane API; leave as is. |
| `PLANE_ROLE` | Plane Worker | worker | Plane backend process this service runs (api, worker or beat). Leave as is. |
| `SECRET_KEY` | Plane Worker | (secret) | Shared with Plane API; leave as is. |
| `DATABASE_URL` | Plane Worker | - | Shared with Plane API; leave as is. |
| `PLANE_VERSION` | Plane Worker | - | Plane version, taken from PLANE_VERSION on Plane API. Change it there. |
| `FILE_SIZE_LIMIT` | Plane Worker | - | Shared with Plane API; leave as is. |
| `AWS_ACCESS_KEY_ID` | Plane Worker | - | Shared with Plane API; leave as is. |
| `AWS_S3_BUCKET_NAME` | Plane Worker | - | Shared with Plane API; leave as is. |
| `MINIO_ENDPOINT_SSL` | Plane Worker | - | Shared with Plane API; leave as is. |
| `AWS_S3_ENDPOINT_URL` | Plane Worker | - | Shared with Plane API; leave as is. |
| `CORS_ALLOWED_ORIGINS` | Plane Worker | - | Shared with Plane API; leave as is. |
| `AWS_SECRET_ACCESS_KEY` | Plane Worker | (secret) | Shared with Plane API; leave as is. |
| `LIVE_SERVER_SECRET_KEY` | Plane Worker | (secret) | Shared with Plane API; leave as is. |
| `CELERY_WORKER_CONCURRENCY` | Plane Worker | 2 | Number of Celery worker processes. Celery would otherwise start one per CPU of the Railway host, which inflates memory and cost. |
| `POSTGRES_DB` | Postgres | railway | Database name. |
| `DATABASE_URL` | Postgres | - | Connection string used by Plane, over the private network. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated at deploy time. |
| `RABBITMQ_NODENAME` | RabbitMQ | rabbit@localhost | Fixed node name so RabbitMQ finds its data again after each redeploy (Railway changes the container hostname). |
| `RABBITMQ_DEFAULT_PASS` | RabbitMQ | - | RabbitMQ password, generated at deploy time. |
| `RABBITMQ_DEFAULT_USER` | RabbitMQ | (secret) | RabbitMQ user for Plane. |
| `RABBITMQ_DEFAULT_VHOST` | RabbitMQ | plane | RabbitMQ virtual host for Plane. |
| `RABBITMQ_SERVER_ADDITIONAL_ERL_ARGS` | RabbitMQ | +S 2:2 +sbwt none +sbwtdcpu none +sbwtdio none | Limits Erlang to 2 schedulers without busy-waiting, instead of one per CPU of the Railway host. |
| `PORT` | Plane API | 8000 | Port the API listens on, used by the Plane proxy and the health check. Leave as is. |
| `WEB_URL` | Plane API | - | Public URL of your Plane instance. Set it to https://your.domain if you add a custom domain. |
| `AMQP_URL` | Plane API | - | RabbitMQ connection string for the Celery task queue, over the private network. |
| `REDIS_URL` | Plane API | - | Redis connection string over the private network. |
| `USE_MINIO` | Plane API | 1 | Uploads go to the Storage service through the Plane domain. Leave as is. |
| `ADMIN_NAME` | Plane API | Admin | First name of the instance administrator. |
| `PLANE_ROLE` | Plane API | api | Plane backend process this service runs (api, worker or beat). Leave as is. |
| `SECRET_KEY` | Plane API | (secret) | Django secret key, generated at deploy time. Do not change it once set. |
| `ADMIN_EMAIL` | Plane API | - | Email you will sign in with. The instance administrator is created with it on first boot. |
| `DATABASE_URL` | Plane API | - | Postgres connection string over the private network. |
| `ENABLE_SIGNUP` | Plane API | 0 | 1 lets anyone with the URL create an account; 0 admits invited people only. Read on first boot only; change it later in God mode. |
| `PLANE_VERSION` | Plane API | v1.4.2 | Tag of the official Plane images (makeplane/plane-*) every Plane service is built from. Set a newer release tag and redeploy the Plane services to upgrade. |
| `ADMIN_PASSWORD` | Plane API | (secret) | Password of the instance administrator, generated at deploy time and used on first boot only. Change it from your Plane profile afterwards. |
| `FILE_SIZE_LIMIT` | Plane API | 5242880 | Maximum upload size in bytes (5 MB). The Plane proxy applies the same limit. |
| `GUNICORN_WORKERS` | Plane API | 1 | Number of API processes. Raise it for large teams; each one adds roughly 150 MB of RAM. |
| `AWS_ACCESS_KEY_ID` | Plane API | - | Storage access key, generated on the Storage service. |
| `AWS_S3_BUCKET_NAME` | Plane API | uploads | Bucket for uploaded files, created automatically on first boot. |
| `MINIO_ENDPOINT_SSL` | Plane API | 1 | Signed upload links use HTTPS, which Railway terminates. Leave as is. |
| `AWS_S3_ENDPOINT_URL` | Plane API | - | Private address of the Storage service. |
| `CORS_ALLOWED_ORIGINS` | Plane API | - | Origins allowed to call the API. Keep it equal to WEB_URL. |
| `AWS_SECRET_ACCESS_KEY` | Plane API | (secret) | Storage secret key, generated on the Storage service. |
| `LIVE_SERVER_SECRET_KEY` | Plane API | (secret) | Shared secret between the API and the live collaboration server, generated at deploy time. |
| `PORT` | Plane Space | 3000 | Port the service listens on, used by the Plane proxy and the health check. Leave as is. |
| `PLANE_VERSION` | Plane Space | - | Plane version, taken from PLANE_VERSION on Plane API. Change it there. |
| `REDISHOST` | Redis | - | Private hostname of Redis. |
| `REDISPORT` | Redis | 6379 | Redis port. |
| `REDISUSER` | Redis | default | Redis user. |
| `REDIS_URL` | Redis | - | Connection string used by Plane, over the private network. |
| `REDISPASSWORD` | Redis | (secret) | Redis password. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated at deploy time. |
| `PORT` | Plane Admin | 3000 | Port the service listens on, used by the Plane proxy and the health check. Leave as is. |
| `PLANE_VERSION` | Plane Admin | - | Plane version, taken from PLANE_VERSION on Plane API. Change it there. |
| `PORT` | Plane Web | 3000 | Port the service listens on, used by the Plane proxy and the health check. Leave as is. |
| `PLANE_VERSION` | Plane Web | - | Plane version, taken from PLANE_VERSION on Plane API. Change it there. |
| `PORT` | Plane | 8080 | Port the proxy listens on; the public domain points to it. Leave as is. |
| `API_HOST` | Plane | - | Private address of a Plane service the proxy routes to. Leave as is. |
| `WEB_HOST` | Plane | - | Private address of a Plane service the proxy routes to. Leave as is. |
| `LIVE_HOST` | Plane | - | Private address of a Plane service the proxy routes to. Leave as is. |
| `ADMIN_HOST` | Plane | - | Private address of a Plane service the proxy routes to. Leave as is. |
| `SPACE_HOST` | Plane | - | Private address of a Plane service the proxy routes to. Leave as is. |
| `BUCKET_NAME` | Plane | - | Uploads bucket, taken from Plane API. |
| `STORAGE_HOST` | Plane | - | Private address of a Plane service the proxy routes to. Leave as is. |
| `PLANE_VERSION` | Plane | - | Plane version, taken from PLANE_VERSION on Plane API. Change it there. |
| `FILE_SIZE_LIMIT` | Plane | - | Maximum upload size, taken from Plane API. |
| `PORT` | Plane Live | 3000 | Port the service listens on, used by the Plane proxy and the health check. Leave as is. |
| `REDIS_URL` | Plane Live | - | Redis connection string; family=0 lets the Node client use IPv4 or IPv6. |
| `API_BASE_URL` | Plane Live | - | Private address of the Plane API. |
| `PLANE_VERSION` | Plane Live | - | Plane version, taken from PLANE_VERSION on Plane API. Change it there. |
| `LIVE_SERVER_SECRET_KEY` | Plane Live | (secret) | Shared with Plane API; leave as is. |
| `PORT` | Storage | 9000 | S3 API port, used by Plane and the health check. Leave as is. |
| `MINIO_ROOT_USER` | Storage | (secret) | Storage access key, generated at deploy time. |
| `MINIO_ROOT_PASSWORD` | Storage | (secret) | Storage secret key, generated at deploy time. |
| `WEB_URL` | Plane Beat | - | Shared with Plane API; leave as is. |
| `AMQP_URL` | Plane Beat | - | Shared with Plane API; leave as is. |
| `REDIS_URL` | Plane Beat | - | Shared with Plane API; leave as is. |
| `USE_MINIO` | Plane Beat | - | Shared with Plane API; leave as is. |
| `PLANE_ROLE` | Plane Beat | beat | Plane backend process this service runs (api, worker or beat). Leave as is. |
| `SECRET_KEY` | Plane Beat | (secret) | Shared with Plane API; leave as is. |
| `DATABASE_URL` | Plane Beat | - | Shared with Plane API; leave as is. |
| `PLANE_VERSION` | Plane Beat | - | Plane version, taken from PLANE_VERSION on Plane API. Change it there. |
| `FILE_SIZE_LIMIT` | Plane Beat | - | Shared with Plane API; leave as is. |
| `AWS_ACCESS_KEY_ID` | Plane Beat | - | Shared with Plane API; leave as is. |
| `AWS_S3_BUCKET_NAME` | Plane Beat | - | Shared with Plane API; leave as is. |
| `MINIO_ENDPOINT_SSL` | Plane Beat | - | Shared with Plane API; leave as is. |
| `AWS_S3_ENDPOINT_URL` | Plane Beat | - | Shared with Plane API; leave as is. |
| `CORS_ALLOWED_ORIGINS` | Plane Beat | - | Shared with Plane API; leave as is. |
| `AWS_SECRET_ACCESS_KEY` | Plane Beat | (secret) | Shared with Plane API; leave as is. |
| `LIVE_SERVER_SECRET_KEY` | Plane Beat | (secret) | Shared with Plane API; leave as is. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/var/lib/rabbitmq`
- **Healthcheck:** `/`
- **Healthcheck:** `/spaces/`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/live/health`
- **Healthcheck:** `/minio/health/ready`

**Category:** Other · **Languages:** Python, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/plane-1)
