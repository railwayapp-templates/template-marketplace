# Deploy NocoDB 2026.10 Airtable Alternative (Postgres, Redis, Worker, S3) on Railway

Spreadsheet UI on Postgres with a job worker, Redis and Bucket uploads.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nocodb-202610-airtable-alternative-postg)

## About

NocoDB turns a PostgreSQL database into a collaborative spreadsheet: grids, forms, kanban, gallery and calendar views, plus REST APIs for every table. This template runs NocoDB 2026.10 with a background job worker, PostgreSQL 18, Redis and a Railway Bucket for attachments.

A production NocoDB installation has a web service that serves the app and APIs, and a worker that runs long jobs such as CSV and Airtable imports, exports, base duplication and webhooks. They share a PostgreSQL metadata database, a Redis job queue and a file store. Upstream's compose file shares one Docker volume between the two; Railway volumes belong to a single service, so this template stores attachments in a private Railway Bucket and serves them through signed URLs.

The super admin is created from your variables on the first start, so nobody can claim the instance before you, and sign-up is switched to invite-only.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| NocoDB | [baranberkay96/nocodb-railway](https://github.com/baranberkay96/nocodb-railway) (branch: main) (root: /services/nocodb) | Web service |
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| NocoDB Worker | [baranberkay96/nocodb-railway](https://github.com/baranberkay96/nocodb-railway) (branch: main) (root: /services/nocodb) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | NocoDB | 8080 | Port NocoDB listens on. |
| `NC_DB` | NocoDB | - | NocoDB metadata database (private network). |
| `NC_REDIS_URL` | NocoDB | - | Redis for cache and the job queue shared with the worker. |
| `NC_S3_REGION` | NocoDB | - | Bucket region. |
| `NC_SMTP_FROM` | NocoDB | - | Optional sender address (SMTP needs Railway Pro; NocoDB's App Store also has HTTP e-mail plugins). |
| `NC_SMTP_HOST` | NocoDB | - | Optional SMTP host. |
| `NC_SMTP_PORT` | NocoDB | - | Optional SMTP port. |
| `NC_PUBLIC_URL` | NocoDB | - | Public URL used in links and e-mails. Change it when you add a custom domain. |
| `NC_ADMIN_EMAIL` | NocoDB | - | Super admin e-mail, created on the first start. |
| `NC_S3_ENDPOINT` | NocoDB | - | Bucket endpoint. |
| `NC_DISABLE_TELE` | NocoDB | true | Turn off anonymous usage telemetry. |
| `NC_S3_ACCESS_KEY` | NocoDB | - | Bucket access key. |
| `NC_SMTP_PASSWORD` | NocoDB | (secret) | Optional SMTP password. |
| `NC_SMTP_USERNAME` | NocoDB | (secret) | Optional SMTP user name. |
| `NC_ADMIN_PASSWORD` | NocoDB | (secret) | Super admin password (8+ characters). NocoDB re-applies it on every start. |
| `NC_S3_BUCKET_NAME` | NocoDB | - | Railway Bucket for attachments. |
| `NC_AUTH_JWT_SECRET` | NocoDB | (secret) | Signs login tokens. Changing it logs everyone out. |
| `NC_S3_ACCESS_SECRET` | NocoDB | (secret) | Bucket secret key. |
| `NC_INVITE_ONLY_SIGNUP` | NocoDB | true | true: the start script turns on invite-only sign-up. false: manage it in Account settings. |
| `NC_SECURE_ATTACHMENTS` | NocoDB | true | Serve attachments through signed URLs (the Bucket is private). |
| `NC_S3_FORCE_PATH_STYLE` | NocoDB | false | Railway Buckets use virtual-hosted-style URLs. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by Baserow (cache, websockets, Celery broker). |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |
| `PORT` | NocoDB Worker | 8080 | Port of the worker's internal API (healthcheck). |
| `NC_DB` | NocoDB Worker | - | NocoDB metadata database (private network). |
| `NC_REDIS_URL` | NocoDB Worker | - | Redis for cache and the job queue shared with the worker. |
| `NC_S3_REGION` | NocoDB Worker | - | Bucket region. |
| `NC_PUBLIC_URL` | NocoDB Worker | - | Public URL used in links and e-mails. Change it when you add a custom domain. |
| `NC_ADMIN_EMAIL` | NocoDB Worker | - | Super admin e-mail, created on the first start. |
| `NC_S3_ENDPOINT` | NocoDB Worker | - | Bucket endpoint. |
| `NC_DISABLE_TELE` | NocoDB Worker | - | Turn off anonymous usage telemetry. |
| `NC_S3_ACCESS_KEY` | NocoDB Worker | - | Bucket access key. |
| `NC_ADMIN_PASSWORD` | NocoDB Worker | (secret) | Super admin password (8+ characters). NocoDB re-applies it on every start. |
| `NC_S3_BUCKET_NAME` | NocoDB Worker | - | Railway Bucket for attachments. |
| `NC_AUTH_JWT_SECRET` | NocoDB Worker | (secret) | Signs login tokens. Changing it logs everyone out. |
| `NC_S3_ACCESS_SECRET` | NocoDB Worker | (secret) | Bucket secret key. |
| `NC_WORKER_CONTAINER` | NocoDB Worker | true | Run as the background job worker. |
| `NC_SECURE_ATTACHMENTS` | NocoDB Worker | - | Serve attachments through signed URLs (the Bucket is private). |
| `NC_S3_FORCE_PATH_STYLE` | NocoDB Worker | - | Railway Buckets use virtual-hosted-style URLs. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by Baserow. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/usr/app/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Tags:** nocodb, airtable-alternative, no-code, database, spreadsheet · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/nocodb-202610-airtable-alternative-postg)
