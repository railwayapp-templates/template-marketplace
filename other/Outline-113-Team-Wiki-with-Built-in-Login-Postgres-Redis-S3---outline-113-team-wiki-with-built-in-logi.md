# Deploy Outline 1.13 Team Wiki with Built-in Login (Postgres, Redis, S3) on Railway

Team knowledge base with e-mail login, job worker, Postgres and Bucket.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/outline-113-team-wiki-with-built-in-logi)

## About

Outline is a fast, collaborative knowledge base for teams: nested documents, real-time editing, Markdown shortcuts, search, comments and a public sharing option. This template runs Outline 1.13 with a background worker, PostgreSQL 18, Redis, a Railway Bucket for files and a small login service, so you can sign in right after the first deploy.

Outline does not have its own passwords: users sign in through an identity provider (Slack, Google, Microsoft, OIDC) or by e-mail magic links, which need SMTP. Railway allows outbound SMTP only on the Pro plan, and OAuth apps take setup time, so this template adds Dex, a lightweight OpenID Connect provider with e-mail and password logins. Your admin login is generated at deploy time.

On a fresh database Outline also exposes a "create workspace" endpoint that anyone could use. The template creates the workspace and its first admin in a pre-deploy step, before the public site serves. Attachments, avatars and imports live in a private Railway Bucket, so the web and worker services share them without a volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| Dex | [baranberkay96/outline-railway](https://github.com/baranberkay96/outline-railway) (branch: main) (root: /services/dex) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Outline | [baranberkay96/outline-railway](https://github.com/baranberkay96/outline-railway) (branch: main) (root: /services/outline) | Web service |
| Outline Worker | [baranberkay96/outline-railway](https://github.com/baranberkay96/outline-railway) (branch: main) (root: /services/outline) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by Outline. |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |
| `PORT` | Dex | 5556 | Port Dex listens on. |
| `DEX_ISSUER` | Dex | - | Public URL of the Dex login service. |
| `OUTLINE_URL` | Dex | - | Outline's public URL (allowed redirect). |
| `OIDC_CLIENT_ID` | Dex | outline | OAuth client id for Outline. |
| `DEX_EXTRA_USERS` | Dex | - | More logins, comma-separated email:password pairs (12+ character passwords, no spaces or commas). Redeploy Dex after a change. |
| `OIDC_CLIENT_SECRET` | Dex | (secret) | OAuth client secret shared with Outline. |
| `OUTLINE_ADMIN_EMAIL` | Dex | - | Admin login (from the Outline service). |
| `OUTLINE_ADMIN_PASSWORD` | Dex | (secret) | Admin password (from the Outline service). |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL (Outline builds its own from the parts). |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `URL` | Outline | - | Public URL of Outline. Change it (and redeploy Dex) when you add a custom domain. |
| `PORT` | Outline | 3000 | Port Outline listens on. |
| `NODE_ENV` | Outline | production | Run Outline in production mode. |
| `SERVICES` | Outline | web,websockets,collaboration | Outline services in this container; background jobs run in Outline Worker. |
| `PGSSLMODE` | Outline | disable | Private network traffic needs no TLS (Railway's Postgres certificate is self-signed). |
| `REDIS_URL` | Outline | - | Redis for queues, websockets and caching. |
| `SMTP_HOST` | Outline | - | Optional SMTP host for notification e-mails and e-mail sign-in (Railway allows SMTP on Pro). |
| `SMTP_PORT` | Outline | - | Optional SMTP port. |
| `AWS_REGION` | Outline | - | Bucket region. |
| `SECRET_KEY` | Outline | (secret) | Encrypts sessions and secrets (32-byte hex). Never change it after the first start. |
| `FORCE_HTTPS` | Outline | true | Redirect plain HTTP to HTTPS (Railway terminates TLS). |
| `OIDC_SCOPES` | Outline | openid profile email | Scopes requested from Dex. |
| `DATABASE_URL` | Outline | - | Postgres on the private network. |
| `FILE_STORAGE` | Outline | s3 | Store attachments, avatars and imports in the Railway Bucket. |
| `UTILS_SECRET` | Outline | (secret) | Secret for Outline's internal utility endpoints. |
| `OIDC_AUTH_URI` | Outline | - | Dex login page (public). |
| `SMTP_PASSWORD` | Outline | (secret) | Optional SMTP password. |
| `SMTP_USERNAME` | Outline | (secret) | Optional SMTP user name. |
| `ENABLE_UPDATES` | Outline | false | true: send anonymous usage statistics to Outline and check for updates. |
| `OIDC_CLIENT_ID` | Outline | - | OAuth client id shared with Dex. |
| `OIDC_TOKEN_URI` | Outline | (secret) | Dex token endpoint (private network). |
| `SMTP_FROM_EMAIL` | Outline | - | Optional sender address for e-mails. |
| `WEB_CONCURRENCY` | Outline | 1 | Web processes (the collaboration service needs 1 without REDIS_COLLABORATION_URL). |
| `DEFAULT_LANGUAGE` | Outline | en_US | Default interface language (e.g. de_DE, fr_FR, tr_TR). |
| `AWS_ACCESS_KEY_ID` | Outline | - | Bucket access key. |
| `OIDC_DISPLAY_NAME` | Outline | Email and password | Label of the sign-in button. |
| `OIDC_USERINFO_URI` | Outline | - | Dex userinfo endpoint (private network). |
| `OIDC_CLIENT_SECRET` | Outline | (secret) | OAuth client secret shared with Dex. |
| `OUTLINE_ADMIN_NAME` | Outline | Admin | Display name of the first admin. |
| `BUCKET_CORS_ENABLED` | Outline | true | Pre-deploy sets the Bucket CORS rule that browser uploads need (origin: URL). |
| `OUTLINE_ADMIN_EMAIL` | Outline | - | E-mail of the first admin and their login name. Put your own address here before the first deploy. |
| `AWS_S3_UPLOAD_METHOD` | Outline | put | Browsers upload with presigned PUT requests. |
| `RATE_LIMITER_ENABLED` | Outline | true | Per-IP API rate limiting. |
| `AWS_SECRET_ACCESS_KEY` | Outline | (secret) | Bucket secret key. |
| `OUTLINE_ADMIN_PASSWORD` | Outline | (secret) | Admin password for the login page (12+ characters). Change it here and redeploy Dex. |
| `OUTLINE_WORKSPACE_NAME` | Outline | Outline | Name of the workspace created on the first deploy. |
| `AWS_S3_FORCE_PATH_STYLE` | Outline | false | Railway Buckets use virtual-hosted-style URLs. |
| `AWS_S3_UPLOAD_BUCKET_URL` | Outline | - | Bucket endpoint. |
| `AWS_S3_UPLOAD_BUCKET_NAME` | Outline | - | Bucket name. |
| `FILE_STORAGE_UPLOAD_MAX_SIZE` | Outline | 262144000 | Largest attachment in bytes (250 MB). |
| `URL` | Outline Worker | - | Public URL of Outline. Change it (and redeploy Dex) when you add a custom domain. |
| `PORT` | Outline Worker | 3000 | Port of the worker's health endpoint (private). |
| `NODE_ENV` | Outline Worker | - | Run Outline in production mode. |
| `SERVICES` | Outline Worker | worker | Run Outline's background job worker (imports, exports, notifications, cleanup). |
| `PGSSLMODE` | Outline Worker | - | Private network traffic needs no TLS (Railway's Postgres certificate is self-signed). |
| `REDIS_URL` | Outline Worker | - | Redis for queues, websockets and caching. |
| `SMTP_HOST` | Outline Worker | - | Optional SMTP host for notification e-mails and e-mail sign-in (Railway allows SMTP on Pro). |
| `SMTP_PORT` | Outline Worker | - | Optional SMTP port. |
| `AWS_REGION` | Outline Worker | - | Bucket region. |
| `SECRET_KEY` | Outline Worker | (secret) | Encrypts sessions and secrets (32-byte hex). Never change it after the first start. |
| `DATABASE_URL` | Outline Worker | - | Postgres on the private network. |
| `FILE_STORAGE` | Outline Worker | - | Store attachments, avatars and imports in the Railway Bucket. |
| `UTILS_SECRET` | Outline Worker | (secret) | Secret for Outline's internal utility endpoints. |
| `SMTP_PASSWORD` | Outline Worker | (secret) | Optional SMTP password. |
| `SMTP_USERNAME` | Outline Worker | (secret) | Optional SMTP user name. |
| `ENABLE_UPDATES` | Outline Worker | - | true: send anonymous usage statistics to Outline and check for updates. |
| `SMTP_FROM_EMAIL` | Outline Worker | - | Optional sender address for e-mails. |
| `WEB_CONCURRENCY` | Outline Worker | - | Web processes (the collaboration service needs 1 without REDIS_COLLABORATION_URL). |
| `DEFAULT_LANGUAGE` | Outline Worker | - | Default interface language (e.g. de_DE, fr_FR, tr_TR). |
| `AWS_ACCESS_KEY_ID` | Outline Worker | - | Bucket access key. |
| `AWS_S3_UPLOAD_METHOD` | Outline Worker | - | Browsers upload with presigned PUT requests. |
| `AWS_SECRET_ACCESS_KEY` | Outline Worker | (secret) | Bucket secret key. |
| `AWS_S3_FORCE_PATH_STYLE` | Outline Worker | - | Railway Buckets use virtual-hosted-style URLs. |
| `AWS_S3_UPLOAD_BUCKET_URL` | Outline Worker | - | Bucket endpoint. |
| `AWS_S3_UPLOAD_BUCKET_NAME` | Outline Worker | - | Bucket name. |
| `FILE_STORAGE_UPLOAD_MAX_SIZE` | Outline Worker | - | Largest attachment in bytes (250 MB). |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/.well-known/openid-configuration`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/_health`

**Category:** Other · **Tags:** outline, wiki, knowledge-base, notion-alternative, documentation · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/outline-113-team-wiki-with-built-in-logi)
