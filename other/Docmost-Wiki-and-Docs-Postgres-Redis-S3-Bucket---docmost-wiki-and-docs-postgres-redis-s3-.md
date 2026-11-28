# Deploy Docmost Wiki and Docs (Postgres, Redis, S3 Bucket) on Railway

Real-time collaborative wiki with spaces; owner preset, files in Bucket.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/docmost-wiki-and-docs-postgres-redis-s3-)

## About

Docmost is an open-source collaborative wiki and documentation tool, an alternative to Confluence and Notion: spaces, nested pages, real-time co-editing, comments, page history, diagrams (Draw.io, Excalidraw, Mermaid) and permissions. This template runs Docmost with PostgreSQL 18, Redis and a Railway Bucket for files, with your workspace and owner account created on the first deploy.

Docmost needs PostgreSQL for content, Redis for real-time collaboration and background jobs, and file storage for attachments. On a fresh database it shows an open "create workspace" page, and whoever submits it first owns the instance. This template creates the workspace and the owner from your variables in a pre-deploy step on a private port, before the public site serves.

Attachments go to a private Railway Bucket through Docmost's S3 driver, so the Docmost service has no volume and redeploys without data loss. New members join through workspace invitations.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Docmost | [baranberkay96/docmost-railway](https://github.com/baranberkay96/docmost-railway) (branch: main) (root: /services/docmost) | Web service |
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Docmost | 3000 | Port Docmost listens on. |
| `APP_URL` | Docmost | - | Public URL of Docmost. Change it when you add a custom domain. |
| `REDIS_URL` | Docmost | - | Redis for real-time collaboration, queues and caching. |
| `SMTP_HOST` | Docmost | - | Optional SMTP host. |
| `SMTP_PORT` | Docmost | 587 | SMTP port. |
| `APP_SECRET` | Docmost | (secret) | Signs sessions and tokens (32+ characters). Changing it logs everyone out. |
| `MAIL_DRIVER` | Docmost | smtp | smtp or postmark. Postmark works on every Railway plan (HTTP API); SMTP needs Pro. |
| `DATABASE_URL` | Docmost | - | Postgres on the private network. |
| `AWS_S3_BUCKET` | Docmost | - | Bucket name. |
| `AWS_S3_REGION` | Docmost | - | Bucket region. |
| `SMTP_PASSWORD` | Docmost | (secret) | Optional SMTP password. |
| `SMTP_USERNAME` | Docmost | (secret) | Optional SMTP user name. |
| `MAIL_FROM_NAME` | Docmost | Docmost | Sender name. |
| `POSTMARK_TOKEN` | Docmost | (secret) | Optional Postmark server token (with MAIL_DRIVER=postmark). |
| `STORAGE_DRIVER` | Docmost | s3 | Store attachments in the Railway Bucket. |
| `AWS_S3_ENDPOINT` | Docmost | - | Bucket endpoint. |
| `DISABLE_TELEMETRY` | Docmost | true | Turn off anonymous usage telemetry. |
| `MAIL_FROM_ADDRESS` | Docmost | noreply@example.com | Sender address for invitations and password resets. |
| `DOCMOST_ADMIN_NAME` | Docmost | Admin | Owner display name. |
| `DOCMOST_ADMIN_EMAIL` | Docmost | admin@example.com | Owner login e-mail, created on the first deploy. Use your own address. |
| `AWS_S3_ACCESS_KEY_ID` | Docmost | - | Bucket access key. |
| `DOCMOST_ADMIN_PASSWORD` | Docmost | (secret) | Owner password (12-70 characters), used on the first deploy only; change it later in Account settings. |
| `DOCMOST_WORKSPACE_NAME` | Docmost | Docmost | Name of the workspace created on the first deploy. |
| `FILE_UPLOAD_SIZE_LIMIT` | Docmost | 50mb | Largest upload. |
| `AWS_S3_FORCE_PATH_STYLE` | Docmost | false | Railway Buckets use virtual-hosted-style URLs. |
| `AWS_S3_SECRET_ACCESS_KEY` | Docmost | (secret) | Bucket secret key. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by Docmost. |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL (Docmost uses its own DATABASE_URL). |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Tags:** docmost, wiki, documentation, confluence-alternative, notion-alternative · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/docmost-wiki-and-docs-postgres-redis-s3-)
