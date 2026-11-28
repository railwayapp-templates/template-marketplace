# Deploy Typebot: Chatbot builder, Typeform alternative on Railway

Visual chatbot builder; sign-in, uploads and email work on first deploy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/typebot-chatbot-builder-typeform-alterna)

## About

[![Watch: Creating a typebot](https://img.youtube.com/vi/jp3ggg_42-M/maxresdefault.jpg)](https://www.youtube.com/watch?v=jp3ggg_42-M)

▶ [Watch: Creating a typebot](https://www.youtube.com/watch?v=jp3ggg_42-M) (video by Typebot)

Typebot is an open-source visual chatbot builder, a self-hosted Typeform and Landbot alternative: you drag blocks for messages, questions, file uploads, conditions and integrations, publish the bot, and embed it on any website. This template gives you a working instance on the first deploy, without setting up an email provider or object storage yourself: sign-in codes arrive in a built-in inbox, and file and image uploads go to a Railway bucket. Every image is pinned to an exact version tested together.

Typebot runs as two web apps: the builder, where you and your team design bots and read results, and the viewer, where visitors chat with published bots. Both share one Postgres database. Sign-in is passwordless: Typebot emails a six-digit code. Here those codes land in a private Mailpit inbox behind its own password, so sign-in works on any Railway plan. Sign-up is closed: only the email you enter at deploy time, and people you invite, can create accounts. Your workspace gets the unlimited plan, so no chat caps apply.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Builder | `baptistearno/typebot-builder:3.19.1` | Web service |
| Redis | `redis:8.2.11` | Database |
| Viewer | `baptistearno/typebot-viewer:3.19.1` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6` | Database |
| Media | `rclone/rclone:1.76.0` | Web service |
| Mailpit | `axllent/mailpit:v1.33.1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Builder | 3000 | [Do not change] Port the builder listens on. |
| `S3_SSL` | Builder | true | [Do not change] Reach bucket storage over HTTPS. |
| `S3_PORT` | Builder | 443 | [Do not change] Bucket storage port. |
| `HOSTNAME` | Builder | :: | [Do not change] Listen address, so the builder answers on Railway's private network too. |
| `REDIS_URL` | Builder | - | [Do not change] Connection string to the bundled Redis. |
| `S3_BUCKET` | Builder | - | [Do not change] Name of the bundled bucket for uploads. |
| `S3_REGION` | Builder | - | [Do not change] Region of the bundled bucket. |
| `SMTP_HOST` | Builder | - | Mail server for sign-in codes. Ships pointed at the bundled Mailpit inbox. |
| `SMTP_PORT` | Builder | 1025 | Mail server port. |
| `ADMIN_EMAIL` | Builder | - | Your email. It signs in as administrator with the unlimited plan. |
| `S3_ENDPOINT` | Builder | t3.storageapi.dev | [Do not change] Host of Railway's bucket storage, without https://. |
| `SMTP_SECURE` | Builder | false | Use TLS from the first byte (port 465). |
| `DATABASE_URL` | Builder | - | [Do not change] Connection string to the bundled Postgres. |
| `NEXTAUTH_URL` | Builder | - | Public address of the builder. Change it if you add a custom domain. |
| `S3_ACCESS_KEY` | Builder | - | [Do not change] Bucket access key. |
| `S3_SECRET_KEY` | Builder | (secret) | [Do not change] Bucket secret key. |
| `SMTP_PASSWORD` | Builder | (secret) | Mail server password. |
| `SMTP_USERNAME` | Builder | (secret) | Mail server username. |
| `DISABLE_SIGNUP` | Builder | true | Only the admin email and invited people can create accounts. |
| `SMTP_IGNORE_TLS` | Builder | true | Skip STARTTLS. Set to false for a real mail provider. |
| `ENCRYPTION_SECRET` | Builder | (secret) | [Do not change] Encrypts sessions and stored credentials. Changing it signs everyone out and breaks saved credentials. |
| `NEXT_PUBLIC_SMTP_FROM` | Builder | - | Sender of sign-in codes and notifications. |
| `DEFAULT_WORKSPACE_PLAN` | Builder | UNLIMITED | Plan given to new workspaces. |
| `NEXT_PUBLIC_VIEWER_URL` | Builder | - | Public address where visitors chat with published bots. |
| `S3_PUBLIC_CUSTOM_DOMAIN` | Builder | - | [Do not change] Public address that serves uploaded images to visitors. |
| `REDISHOST` | Redis | - | [Do not change] Private hostname of Redis. |
| `REDISPORT` | Redis | 6379 | [Do not change] Port Redis listens on. |
| `REDISUSER` | Redis | default | [Do not change] Redis user. |
| `REDIS_URL` | Redis | - | [Do not change] Private connection string, used by Typebot. |
| `REDISPASSWORD` | Redis | (secret) | [Do not change] Redis password, for clients. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. |
| `PORT` | Viewer | 3000 | [Do not change] Port the viewer listens on. |
| `S3_SSL` | Viewer | - | [Do not change] Set on the builder. |
| `S3_PORT` | Viewer | - | [Do not change] Set on the builder. |
| `HOSTNAME` | Viewer | :: | [Do not change] Listen address, so the viewer answers on Railway's private network too. |
| `REDIS_URL` | Viewer | - | [Do not change] Connection string to the bundled Redis. |
| `S3_BUCKET` | Viewer | - | [Do not change] Set on the builder. |
| `S3_REGION` | Viewer | - | [Do not change] Set on the builder. |
| `SMTP_HOST` | Viewer | - | [Do not change] Mail server, set on the builder. |
| `SMTP_PORT` | Viewer | - | [Do not change] Mail server port, set on the builder. |
| `ADMIN_EMAIL` | Viewer | - | [Do not change] Admin email, set on the builder. |
| `S3_ENDPOINT` | Viewer | - | [Do not change] Bucket storage host, set on the builder. |
| `SMTP_SECURE` | Viewer | - | [Do not change] Set on the builder. |
| `DATABASE_URL` | Viewer | - | [Do not change] Connection string to the bundled Postgres. |
| `NEXTAUTH_URL` | Viewer | - | [Do not change] Public address of the builder. |
| `S3_ACCESS_KEY` | Viewer | - | [Do not change] Set on the builder. |
| `S3_SECRET_KEY` | Viewer | (secret) | [Do not change] Set on the builder. |
| `SMTP_PASSWORD` | Viewer | (secret) | [Do not change] Mail server password, set on the builder. |
| `SMTP_USERNAME` | Viewer | (secret) | [Do not change] Mail server username, set on the builder. |
| `SMTP_IGNORE_TLS` | Viewer | - | [Do not change] Set on the builder. |
| `ENCRYPTION_SECRET` | Viewer | (secret) | [Do not change] Must match the builder's. |
| `NEXT_PUBLIC_SMTP_FROM` | Viewer | - | [Do not change] Mail sender, set on the builder. |
| `DEFAULT_WORKSPACE_PLAN` | Viewer | - | [Do not change] Plan given to new workspaces, set on the builder. |
| `NEXT_PUBLIC_VIEWER_URL` | Viewer | - | Public address where visitors chat with published bots. Change it if you add a custom domain. |
| `S3_PUBLIC_CUSTOM_DOMAIN` | Viewer | - | [Do not change] Set on the builder. |
| `POSTGRES_DB` | Postgres | railway | [Do not change] Name of the database. |
| `DATABASE_URL` | Postgres | - | [Do not change] Private connection string, used by Typebot. |
| `POSTGRES_USER` | Postgres | (secret) | [Do not change] Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public connection string, for backups and outside clients. |
| `PORT` | Media | 8080 | [Do not change] Port the file server listens on. |
| `BUCKET` | Media | - | [Do not change] Bucket whose public folder this serves. |
| `RCLONE_S3_REGION` | Media | - | [Do not change] Bucket region. |
| `RCLONE_S3_ENDPOINT` | Media | - | [Do not change] Bucket storage address. |
| `RCLONE_S3_PROVIDER` | Media | Other | [Do not change] Storage type. |
| `RCLONE_S3_ACCESS_KEY_ID` | Media | - | [Do not change] Bucket access key. |
| `RCLONE_S3_SECRET_ACCESS_KEY` | Media | (secret) | [Do not change] Bucket secret key. |
| `PORT` | Mailpit | 8025 | [Do not change] Port of the inbox web page. |
| `MP_UI_AUTH` | Mailpit | - | [Do not change] Applies the inbox login above. |
| `MAILPIT_USER` | Mailpit | (secret) | Username for the inbox web page. |
| `MP_SMTP_AUTH` | Mailpit | - | [Do not change] Applies the sending login above. |
| `SMTP_PASSWORD` | Mailpit | (secret) | [Do not change] Password Typebot sends mail with. |
| `SMTP_USERNAME` | Mailpit | (secret) | [Do not change] Username Typebot sends mail with. |
| `MP_MAX_MESSAGES` | Mailpit | 500 | Messages kept before the oldest are deleted. |
| `MP_UI_BIND_ADDR` | Mailpit | [::]:8025 | [Do not change] Listen address of the inbox web page. |
| `MAILPIT_PASSWORD` | Mailpit | (secret) | Password for the inbox web page, where your sign-in codes arrive. |
| `MP_SMTP_BIND_ADDR` | Mailpit | [::]:1025 | [Do not change] Listen address for incoming mail on Railway's private network. |
| `MP_DISABLE_VERSION_CHECK` | Mailpit | true | [Do not change] Turns off Mailpit's update check. |
| `MP_SMTP_AUTH_ALLOW_INSECURE` | Mailpit | true | [Do not change] Allows that login without TLS on the private network. |

## Configuration

- **Healthcheck:** `/signin`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/api/healthz`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c 'echo ok | rclone rcat :s3:$BUCKET/public/healthz && exec rclone serve http :s3:$BUCKET/public --addr :$PORT --baseurl /public --read-only --disable-dir-list --disable-zip --dir-cache-time 5s'`
- **Healthcheck:** `/public/healthz`
- **Healthcheck:** `/livez`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/typebot-chatbot-builder-typeform-alterna)
