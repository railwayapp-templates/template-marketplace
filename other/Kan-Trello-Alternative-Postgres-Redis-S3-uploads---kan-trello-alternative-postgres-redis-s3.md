# Deploy Kan Trello Alternative (Postgres, Redis, S3 uploads) on Railway

Open-source kanban boards for teams with Trello import and a secure login.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kan-trello-alternative-postgres-redis-s3)

## About

Kan is an open-source Trello alternative: workspaces, boards, lists and cards with labels, checklists, comments, attachments and a Trello importer. This template runs Kan with PostgreSQL 18, Redis and a Railway Bucket for files, and creates your first account before the site goes online.

Kan is a Next.js application backed by PostgreSQL. It applies its database migrations on start, uses Redis (optional upstream) to keep API rate limits consistent across restarts and replicas, and stores avatars and card attachments in S3-compatible storage. Browsers upload straight to the bucket and read files through signed URLs, so the bucket stays private.

The upstream image has no shell, so the template adds a small Node.js start script. It retries migrations while Postgres starts, sets the Bucket's CORS rule for your domain, and creates the first account from template variables on a temporary server bound to localhost. Public sign-up stays off by default: people you invite to a workspace can register, strangers cannot.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| Kan | [baranberkay96/kan-railway](https://github.com/baranberkay96/kan-railway) (branch: main) (root: /services/kan) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by Kan for rate limiting. |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |
| `PORT` | Kan | 3000 | Port of the Kan web server (public domain target and healthcheck). |
| `LOG_LEVEL` | Kan | info | Log level: debug, info, warn or error. |
| `REDIS_URL` | Kan | - | Redis for API rate limits shared across restarts and replicas (family=0: IPv4 or IPv6). |
| `S3_REGION` | Kan | - | Railway Bucket region (used for signing). |
| `SMTP_HOST` | Kan | - | Optional SMTP server for invitations, magic links and password resets (outbound SMTP needs Railway Pro). |
| `SMTP_PORT` | Kan | - | Optional SMTP port, e.g. 465 or 587. |
| `SMTP_USER` | Kan | (secret) | Optional SMTP user. |
| `EMAIL_FROM` | Kan | - | Optional sender, e.g. Kan <kan@example.com>. |
| `S3_ENDPOINT` | Kan | - | Railway Bucket S3 endpoint for avatars and card attachments. |
| `SMTP_SECURE` | Kan | - | Optional: false for STARTTLS on port 587. |
| `POSTGRES_URL` | Kan | - | PostgreSQL connection over the private network. Migrations run on every start. |
| `SMTP_PASSWORD` | Kan | (secret) | Optional SMTP password. |
| `KAN_ADMIN_NAME` | Kan | Admin | Display name of the first account. |
| `S3_BUCKET_CORS` | Kan | true | Set the Bucket CORS rule for NEXT_PUBLIC_BASE_URL on each start so browsers can upload. false = leave it alone. |
| `KAN_ADMIN_EMAIL` | Kan | admin@example.com | E-mail (login) of the first account, created on the first start before the site opens. Empty = no account is created. |
| `S3_ACCESS_KEY_ID` | Kan | - | Railway Bucket access key. |
| `TRELLO_APP_SECRET` | Kan | (secret) | Optional Trello API secret for the Trello importer. |
| `BETTER_AUTH_SECRET` | Kan | (secret) | Signs sessions (32+ chars). Keep it stable; changing it signs everyone out. |
| `KAN_ADMIN_PASSWORD` | Kan | (secret) | Password of the first account (8-128 chars). Generated; read it here to sign in. Used only on the first start. |
| `TRELLO_APP_API_KEY` | Kan | (secret) | Optional Trello API key for the Trello importer. |
| `S3_FORCE_PATH_STYLE` | Kan | false | Railway Buckets use virtual-hosted-style URLs. |
| `NEXT_PUBLIC_BASE_URL` | Kan | - | Public URL of Kan (links, sign-in callbacks, bucket CORS). Change it when you add a custom domain. |
| `S3_SECRET_ACCESS_KEY` | Kan | (secret) | Railway Bucket secret key. |
| `NEXT_API_BODY_SIZE_LIMIT` | Kan | 10mb | Largest API request body (imports, uploads through the API). |
| `NEXT_PUBLIC_DISABLE_SIGN_UP` | Kan | true | true = only people invited to a workspace can create accounts. Set to false for open sign-up. |
| `NEXT_PUBLIC_ALLOW_CREDENTIALS` | Kan | (secret) | Enable e-mail and password sign-in. |
| `NEXT_PUBLIC_AVATAR_BUCKET_NAME` | Kan | - | Bucket for avatars (served through signed URLs; the bucket stays private). |
| `NEXT_PUBLIC_ATTACHMENTS_BUCKET_NAME` | Kan | - | Bucket for card attachments (signed URLs). |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Tags:** kan, kanban, trello-alternative, project-management, boards · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/kan-trello-alternative-postgres-redis-s3)
