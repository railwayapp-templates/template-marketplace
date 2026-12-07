# Deploy Plane | Jira & Linear Alternative, Email on Any Plan on Railway

Self-hosted Plane 1.5: email invites on any plan, files in a Railway bucket

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/plane-1)

## About

![Plane running on Railway](https://raw.githubusercontent.com/jean82290/plane-railway/main/assets/screenshot.jpg)

Plane is the open-source project management tool and a self-hosted alternative to Jira, Linear and Asana. Teams track work items in list, board, calendar and timeline layouts, plan sprints with cycles, group work into modules, write specs in Pages and triage requests through Intake. This template runs Plane Community Edition v1.5.1 (AGPL-3.0), the free self-hosted edition.

Plane is not one container: it runs a web app, a Space app for published views, an admin app, a real-time collaboration server, a Django API, a Celery worker and scheduler and its own proxy, on top of Postgres, Redis, RabbitMQ and S3-compatible storage. This template deploys the official Plane images as separate Railway services on the private network, with only the proxy exposed, and fixes what a plain Docker setup gets wrong on Railway:

- **Email works on every plan.** Railway blocks SMTP below Pro. Paste a Resend, Postmark, Brevo or SendGrid API key into `MAIL_API_KEY` and invitations, sign-in codes and notifications go out over HTTPS.
- **Nobody can claim your instance.** Your administrator is created on first boot, so `/god-mode/` is never open to the first visitor. Sign-ups are closed and every secret is generated.
- **Files in a Railway bucket.** Uploads go straight from the browser to a private bucket through signed URLs: no MinIO to run or back up, and bucket egress is free.
- **Sized for Railway.** Celery and RabbitMQ are capped instead of starting one process per CPU of the host.

![Architecture](https://raw.githubusercontent.com/jean82290/plane-railway/main/assets/architecture.png)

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
| Plane Beat | [jean82290/plane-railway](https://github.com/jean82290/plane-railway) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `WEB_URL` | Plane Worker | - | Shared with Plane API; leave as is. |
| `AMQP_URL` | Plane Worker | - | Shared with Plane API; leave as is. |
| `MAIL_FROM` | Plane Worker | - | Shared with Plane API; set it there. |
| `REDIS_URL` | Plane Worker | - | Shared with Plane API; leave as is. |
| `USE_MINIO` | Plane Worker | - | Shared with Plane API; leave as is. |
| `AWS_REGION` | Plane Worker | - | Shared with Plane API; leave as is. |
| `PLANE_ROLE` | Plane Worker | worker | Plane backend process this service runs (api, worker or beat). Leave as is. |
| `SECRET_KEY` | Plane Worker | (secret) | Shared with Plane API; leave as is. |
| `DATABASE_URL` | Plane Worker | - | Shared with Plane API; leave as is. |
| `MAIL_API_KEY` | Plane Worker | (secret) | Shared with Plane API; set it there. |
| `MAIL_PROVIDER` | Plane Worker | - | Shared with Plane API; set it there. |
| `PLANE_VERSION` | Plane Worker | - | Plane version, taken from PLANE_VERSION on Plane API. Change it there. |
| `FILE_SIZE_LIMIT` | Plane Worker | - | Shared with Plane API; leave as is. |
| `AWS_ACCESS_KEY_ID` | Plane Worker | - | Shared with Plane API; leave as is. |
| `AWS_S3_BUCKET_NAME` | Plane Worker | - | Shared with Plane API; leave as is. |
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
| `MAIL_FROM` | Plane API | - | Optional, with MAIL_API_KEY. Sender address of Plane's emails, on a domain verified with your email provider, e.g. plane@yourdomain.com. |
| `REDIS_URL` | Plane API | - | Redis connection string over the private network. |
| `USE_MINIO` | Plane API | 0 | 0: uploads go straight to the Uploads bucket. Leave as is (1 is for older deployments with a Storage service). |
| `ADMIN_NAME` | Plane API | Admin | First name of the instance administrator. |
| `AWS_REGION` | Plane API | - | Region of the Uploads bucket. Leave as is. |
| `PLANE_ROLE` | Plane API | api | Plane backend process this service runs (api, worker or beat). Leave as is. |
| `SECRET_KEY` | Plane API | (secret) | Django secret key, generated at deploy time. Do not change it once set. |
| `ADMIN_EMAIL` | Plane API | - | Email you will sign in with. The instance administrator is created with it on first boot. |
| `DATABASE_URL` | Plane API | - | Postgres connection string over the private network. |
| `MAIL_API_KEY` | Plane API | (secret) | Optional. API key from Resend, Postmark, Brevo or SendGrid: Plane then sends invitations, sign-in codes and notifications over HTTPS, which works on every Railway plan (SMTP is blocked below Pro). Also set MAIL_FROM. |
| `ENABLE_SIGNUP` | Plane API | 0 | 1 lets anyone with the URL create an account; 0 admits invited people only. Read on first boot only; change it later in God mode. |
| `MAIL_PROVIDER` | Plane API | - | Optional: resend, postmark, brevo or sendgrid. Leave empty to detect it from MAIL_API_KEY. |
| `PLANE_VERSION` | Plane API | v1.5.1 | Tag of the official Plane images (makeplane/plane-*) every Plane service is built from. Set a newer release tag and redeploy the Plane services to upgrade. |
| `ADMIN_PASSWORD` | Plane API | (secret) | Password of the instance administrator, generated at deploy time and used on first boot only. Change it from your Plane profile afterwards. |
| `FILE_SIZE_LIMIT` | Plane API | 52428800 | Maximum upload size in bytes (50 MB). Files go straight to the Uploads bucket. |
| `GUNICORN_WORKERS` | Plane API | 1 | Number of API processes. Raise it for large teams; each one adds roughly 150 MB of RAM. |
| `AWS_ACCESS_KEY_ID` | Plane API | - | Access key of the Uploads bucket. Leave as is. |
| `AWS_S3_BUCKET_NAME` | Plane API | - | S3 name of the Uploads bucket, where attachments and images are stored. Leave as is. |
| `AWS_S3_ENDPOINT_URL` | Plane API | - | S3 endpoint of the Uploads bucket. Leave as is. |
| `CORS_ALLOWED_ORIGINS` | Plane API | - | Origins allowed to call the API. Keep it equal to WEB_URL. |
| `AWS_SECRET_ACCESS_KEY` | Plane API | (secret) | Secret key of the Uploads bucket. Leave as is. |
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
| `PLANE_VERSION` | Plane | - | Plane version, taken from PLANE_VERSION on Plane API. Change it there. |
| `FILE_SIZE_LIMIT` | Plane | - | Maximum upload size, taken from Plane API. |
| `PORT` | Plane Live | 3000 | Port the service listens on, used by the Plane proxy and the health check. Leave as is. |
| `REDIS_URL` | Plane Live | - | Redis connection string; family=0 lets the Node client use IPv4 or IPv6. |
| `API_BASE_URL` | Plane Live | - | Private address of the Plane API. |
| `PLANE_VERSION` | Plane Live | - | Plane version, taken from PLANE_VERSION on Plane API. Change it there. |
| `LIVE_SERVER_SECRET_KEY` | Plane Live | (secret) | Shared with Plane API; leave as is. |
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

**Category:** Other · **Languages:** Python, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/plane-1)
