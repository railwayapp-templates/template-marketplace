# Deploy Typebot 3.19 Chatbot Builder (Postgres, Redis, S3 Files) on Railway

Visual chatbot builder: builder, bot viewer, file storage, login codes.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/typebot-319-chatbot-builder-postgres-red)

## About

Typebot is a visual chatbot builder: drag blocks onto a canvas to build conversational forms, lead-capture bots and AI assistants, then embed them on a website or connect them to WhatsApp. This template runs Typebot 3.19 with its builder, bot viewer, PostgreSQL 18, Redis and S3-compatible file storage.

Typebot has two web apps. The builder is where you design bots, view results and manage workspaces; the viewer serves published bots to visitors. Both share PostgreSQL. Redis rate-limits sign-in requests and handles WhatsApp media. Uploaded images, avatars and visitors' files are stored in an S3 bucket.

Typebot signs people in with a 6-digit code sent by e-mail, and Railway allows outbound SMTP only on the Pro plan. This template adds a small loopback mail relay to the builder: with a free Resend API key the code is e-mailed over HTTPS; without one the code is printed in the Builder's deploy logs, so you can always sign in. Real SMTP and GitHub or Google OAuth remain available.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Files | [baranberkay96/typebot-railway](https://github.com/baranberkay96/typebot-railway) (branch: main) (root: /services/files) | Web service |
| Viewer | [baranberkay96/typebot-railway](https://github.com/baranberkay96/typebot-railway) (branch: main) (root: /services/viewer) | Web service |
| Builder | [baranberkay96/typebot-railway](https://github.com/baranberkay96/typebot-railway) (branch: main) (root: /services/builder) | Web service |
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by Baserow. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Files | 8333 | S3 API port (healthcheck, private network and public file URLs). |
| `S3_BUCKET` | Files | typebot | Bucket created on first start. |
| `S3_ACCESS_KEY` | Files | - | S3 access key used by Builder and Viewer. |
| `S3_SECRET_KEY` | Files | (secret) | S3 secret key used by Builder and Viewer. |
| `PORT` | Viewer | 3000 | Port the viewer listens on. |
| `S3_SSL` | Viewer | - | S3 over TLS (false on the private network). |
| `S3_PORT` | Viewer | - | S3 port. |
| `REDIS_URL` | Viewer | - | Redis connection string. |
| `S3_BUCKET` | Viewer | - | Bucket for uploads. |
| `S3_REGION` | Viewer | - | S3 region label. |
| `S3_ENDPOINT` | Viewer | - | S3 host on the private network. |
| `DATABASE_URL` | Viewer | - | PostgreSQL connection string (private network). |
| `NEXTAUTH_URL` | Viewer | - | Public URL of the builder. |
| `S3_ACCESS_KEY` | Viewer | - | Files access key. |
| `S3_SECRET_KEY` | Viewer | (secret) | Files secret key. |
| `ENCRYPTION_SECRET` | Viewer | (secret) | Same key as the builder. |
| `WEBHOOK_RELAY_SECRET` | Viewer | (secret) | Shared webhook secret. |
| `NEXT_PUBLIC_VIEWER_URL` | Viewer | - | Public URL of this viewer. Change it when you add a custom domain (and on Builder). |
| `S3_PUBLIC_CUSTOM_DOMAIN` | Viewer | - | Public base URL for public files. |
| `NEXT_PUBLIC_BOT_FILE_UPLOAD_MAX_SIZE` | Viewer | - | Maximum visitor upload size in MB. |
| `PORT` | Builder | 3000 | Port the builder listens on (Railway healthcheck and domain). |
| `S3_SSL` | Builder | false | Private network traffic is plain HTTP inside the project. |
| `S3_PORT` | Builder | 8333 | S3 port of the Files service. |
| `REDIS_URL` | Builder | - | Redis for sign-in rate limiting and WhatsApp media (dual-stack lookup). |
| `S3_BUCKET` | Builder | - | Bucket for uploads. |
| `S3_REGION` | Builder | us-east-1 | S3 region label (SeaweedFS accepts any). |
| `SMTP_HOST` | Builder | - | Optional external SMTP server (outbound SMTP needs Railway Pro). Empty: built-in relay (Resend or log codes). |
| `SMTP_PORT` | Builder | 587 | SMTP port for SMTP_HOST. |
| `ADMIN_EMAIL` | Builder | - | Your e-mail address. Sign in with it to get the admin workspace (UNLIMITED plan). Several: comma-separated. |
| `S3_ENDPOINT` | Builder | - | S3 host on the private network. |
| `SMTP_SECURE` | Builder | false | true for implicit TLS (port 465), false for STARTTLS (587). |
| `DATABASE_URL` | Builder | - | PostgreSQL connection string (private network). |
| `NEXTAUTH_URL` | Builder | - | Public URL of the builder. Change it when you add a custom domain. |
| `S3_ACCESS_KEY` | Builder | - | Access key of the Files (S3) service. |
| `S3_SECRET_KEY` | Builder | (secret) | Secret key of the Files (S3) service. |
| `SMTP_PASSWORD` | Builder | (secret) | SMTP password for SMTP_HOST. |
| `SMTP_USERNAME` | Builder | (secret) | SMTP user name for SMTP_HOST. |
| `DISABLE_SIGNUP` | Builder | true | true: only ADMIN_EMAIL and invited people can create accounts. false: open sign-up. |
| `RESEND_API_KEY` | Builder | (secret) | Optional Resend API key. Set it to e-mail sign-in codes and invitations over HTTPS (works on every plan). |
| `GITHUB_CLIENT_ID` | Builder | - | Optional GitHub OAuth app client id (callback: {builder-url}/api/auth/callback/github). |
| `ENCRYPTION_SECRET` | Builder | (secret) | 32-character key that encrypts stored credentials. Shared with Viewer; do not change after first use. |
| `GITHUB_CLIENT_SECRET` | Builder | (secret) | Optional GitHub OAuth app client secret. |
| `WEBHOOK_RELAY_SECRET` | Builder | (secret) | Shared secret for webhook blocks (builder and viewer). |
| `GOOGLE_AUTH_CLIENT_ID` | Builder | - | Optional Google OAuth client id (callback: {builder-url}/api/auth/callback/google). |
| `NEXT_PUBLIC_SMTP_FROM` | Builder | Typebot <onboarding@resend.dev> | Sender of Typebot e-mails. With Resend use an address on a domain you verified there. |
| `DEFAULT_WORKSPACE_PLAN` | Builder | FREE | Plan for new workspaces of non-admin users: FREE, STARTER, PRO, LIFETIME or UNLIMITED. |
| `NEXT_PUBLIC_VIEWER_URL` | Builder | - | Public URL where published bots are served (the Viewer service). |
| `S3_PUBLIC_CUSTOM_DOMAIN` | Builder | - | Public base URL for bot images and avatars (anonymous read of public/ only). |
| `GOOGLE_AUTH_CLIENT_SECRET` | Builder | (secret) | Optional Google OAuth client secret. |
| `NEXT_PUBLIC_BOT_FILE_UPLOAD_MAX_SIZE` | Builder | 10 | Maximum size in MB of each file visitors upload in bots. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by Baserow (cache, websockets, Celery broker). |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Healthcheck:** `/api/healthz`
- **Healthcheck:** `/api/auth/providers`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`

**Category:** AI/ML · **Tags:** typebot, chatbot, chatbot-builder, conversational-forms, no-code · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/typebot-319-chatbot-builder-postgres-red)
