# Deploy Typebot on Railway

Visual chatbot builder with sign-in that works without email setup

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/typebot-3)

## About

Typebot is an open-source chatbot builder. You design conversations visually (lead forms, quizzes, customer support, AI chats with OpenAI or Anthropic), then embed them on your website, share a link, or connect them to WhatsApp. Results are collected in one place and can be sent to Google Sheets, webhooks, Zapier or Make.

Typebot has two web apps: the builder, where you create bots, and the viewer, which runs them for your visitors. They share a PostgreSQL database and Redis, and need S3-compatible storage for images and files used in bots. Typebot signs users in with an emailed link, so it also needs a way to send email.

This template deploys all of it on Railway's private network with persistent volumes, and a Railway Bucket for storage. A built-in mail catcher (Mailpit) receives the sign-in emails, so you can log in right after deploy without configuring an email provider. You can switch to real SMTP later.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.12` | Database |
| typebot-viewer | `baptistearno/typebot-viewer:3.19` | Web service |
| typebot-builder | `baptistearno/typebot-builder:3.19` | Web service |
| files | `rclone/rclone:1.76.0` | Web service |
| mailpit | `axllent/mailpit:v1.34` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |
| `REDISHOST` | Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Redis | 6379 | Redis port |
| `REDISUSER` | Redis | default | Redis user |
| `REDIS_URL` | Redis | - | Private connection URL |
| `REDISPASSWORD` | Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `PORT` | typebot-viewer | 3000 | Port the viewer listens on |
| `S3_SSL` | typebot-viewer | true | Connect to the bucket over HTTPS |
| `HOSTNAME` | typebot-viewer | 0.0.0.0 | Listen on all interfaces |
| `REDIS_URL` | typebot-viewer | - | Redis connection; family=0 enables Railway's IPv6 private network |
| `S3_BUCKET` | typebot-viewer | - | Railway Bucket (auto-configured) |
| `S3_REGION` | typebot-viewer | - | Railway Bucket (auto-configured) |
| `SMTP_HOST` | typebot-viewer | - | Shared with typebot-builder (auto-configured) |
| `SMTP_PORT` | typebot-viewer | - | Shared with typebot-builder (auto-configured) |
| `ADMIN_EMAIL` | typebot-viewer | - | Shared with typebot-builder (auto-configured) |
| `S3_ENDPOINT` | typebot-viewer | - | Railway Bucket endpoint (auto-configured). The start command removes https:// because Typebot expects a host name |
| `SMTP_SECURE` | typebot-viewer | - | Shared with typebot-builder (auto-configured) |
| `DATABASE_URL` | typebot-viewer | - | Postgres connection (auto-configured) |
| `NEXTAUTH_URL` | typebot-viewer | - | Public URL of the builder (auto-configured) |
| `S3_ACCESS_KEY` | typebot-viewer | - | Railway Bucket (auto-configured) |
| `S3_SECRET_KEY` | typebot-viewer | (secret) | Railway Bucket (auto-configured) |
| `SMTP_PASSWORD` | typebot-viewer | (secret) | Shared with typebot-builder (auto-configured) |
| `SMTP_USERNAME` | typebot-viewer | (secret) | Shared with typebot-builder (auto-configured) |
| `SMTP_IGNORE_TLS` | typebot-viewer | - | Shared with typebot-builder (auto-configured) |
| `ENCRYPTION_SECRET` | typebot-viewer | (secret) | Shared with typebot-builder (auto-configured) |
| `NEXT_PUBLIC_SMTP_FROM` | typebot-viewer | - | Shared with typebot-builder (auto-configured) |
| `NEXT_PUBLIC_VIEWER_URL` | typebot-viewer | - | Public URL of this viewer (auto-configured) |
| `S3_PUBLIC_CUSTOM_DOMAIN` | typebot-viewer | - | Public URL for uploaded images and files: the files service, because Railway Buckets are private (auto-configured) |
| `NEXT_PUBLIC_BOT_FILE_UPLOAD_MAX_SIZE` | typebot-viewer | - | Shared with typebot-builder (auto-configured) |
| `PORT` | typebot-builder | 3000 | Port the builder listens on |
| `S3_SSL` | typebot-builder | true | Connect to the bucket over HTTPS |
| `HOSTNAME` | typebot-builder | 0.0.0.0 | Listen on all interfaces |
| `REDIS_URL` | typebot-builder | - | Redis connection; family=0 enables Railway's IPv6 private network |
| `S3_BUCKET` | typebot-builder | - | Railway Bucket (auto-configured) |
| `S3_REGION` | typebot-builder | - | Railway Bucket (auto-configured) |
| `SMTP_HOST` | typebot-builder | - | SMTP server for sign-in links. Default: the Mailpit service. Replace with your provider to send real emails |
| `SMTP_PORT` | typebot-builder | 1025 | SMTP port |
| `ADMIN_EMAIL` | typebot-builder | - | Your email. You sign in with it; it gets the admin role and the unlimited plan |
| `S3_ENDPOINT` | typebot-builder | - | Railway Bucket endpoint (auto-configured). The start command removes https:// because Typebot expects a host name |
| `SMTP_SECURE` | typebot-builder | false | Use TLS from the start (true for port 465) |
| `DATABASE_URL` | typebot-builder | - | Postgres connection (auto-configured) |
| `NEXTAUTH_URL` | typebot-builder | - | Public URL of the builder (auto-configured). Change it if you add a custom domain |
| `S3_ACCESS_KEY` | typebot-builder | - | Railway Bucket (auto-configured) |
| `S3_SECRET_KEY` | typebot-builder | (secret) | Railway Bucket (auto-configured) |
| `SMTP_PASSWORD` | typebot-builder | (secret) | SMTP password (generated for Mailpit) |
| `SMTP_USERNAME` | typebot-builder | (secret) | SMTP user |
| `DISABLE_SIGNUP` | typebot-builder | true | Only ADMIN_EMAIL and invited people can create an account. Set to false to let anyone sign up |
| `SMTP_IGNORE_TLS` | typebot-builder | true | Don't upgrade to TLS (Mailpit on the private network). Set to false for a real provider |
| `ENCRYPTION_SECRET` | typebot-builder | (secret) | Encrypts credentials stored by Typebot (generated, 32 characters). Never change after first deploy |
| `NEXT_PUBLIC_SMTP_FROM` | typebot-builder | - | Sender of emails |
| `DEFAULT_WORKSPACE_PLAN` | typebot-builder | UNLIMITED | Plan for new workspaces. UNLIMITED unlocks all features on your own server |
| `NEXT_PUBLIC_VIEWER_URL` | typebot-builder | - | Public URL where your bots run (auto-configured) |
| `S3_PUBLIC_CUSTOM_DOMAIN` | typebot-builder | - | Public URL for uploaded images and files: the files service, because Railway Buckets are private (auto-configured) |
| `NEXT_PUBLIC_BOT_FILE_UPLOAD_MAX_SIZE` | typebot-builder | 10 | Largest file a bot user can upload, in MB |
| `PORT` | files | 8080 | Port the file server listens on |
| `BUCKET` | files | - | Railway Bucket name (auto-configured) |
| `RCLONE_S3_REGION` | files | - | Railway Bucket (auto-configured) |
| `RCLONE_S3_ENDPOINT` | files | - | Railway Bucket (auto-configured) |
| `RCLONE_S3_PROVIDER` | files | Other | S3-compatible storage |
| `RCLONE_S3_ACCESS_KEY_ID` | files | - | Railway Bucket (auto-configured) |
| `RCLONE_S3_SECRET_ACCESS_KEY` | files | (secret) | Railway Bucket (auto-configured) |
| `PORT` | mailpit | 8025 | Port of the Mailpit web page |
| `MP_UI_AUTH` | mailpit | - | Login for the Mailpit web page (auto-configured) |
| `MP_DATABASE` | mailpit | /data/mailpit.db | Keep caught emails on the volume |
| `MP_SMTP_AUTH` | mailpit | - | SMTP login Typebot uses (auto-configured) |
| `MP_MAX_MESSAGES` | mailpit | 500 | Keep at most this many emails |
| `MP_UI_BIND_ADDR` | mailpit | [::]:8025 | Web page address |
| `MAILPIT_PASSWORD` | mailpit | (secret) | Password for the Mailpit web page, user admin (generated) |
| `MP_SMTP_BIND_ADDR` | mailpit | [::]:1025 | SMTP address on the private network |
| `MP_SMTP_AUTH_ALLOW_INSECURE` | mailpit | true | Allow SMTP login without TLS on the private network |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "export S3_ENDPOINT=${S3_ENDPOINT#https://} && exec ./viewer-entrypoint.sh"`
- **Healthcheck:** `/api/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "export S3_ENDPOINT=${S3_ENDPOINT#https://} && exec ./builder-entrypoint.sh"`
- **Healthcheck:** `/signin`
- **Start command:** `/bin/sh -c "echo ok | rclone rcat :s3:$BUCKET/public/healthz && exec rclone serve http :s3:$BUCKET/public --addr :$PORT --baseurl /public --read-only --disable-dir-list --disable-zip"`
- **Healthcheck:** `/public/healthz`
- **Healthcheck:** `/livez`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/typebot-3)
