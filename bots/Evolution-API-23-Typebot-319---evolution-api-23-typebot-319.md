# Deploy Evolution API 2.3 + Typebot 3.19 on Railway

WhatsApp chatbots without code: Evolution API 2.3 + Typebot flow builder

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution-api-23-typebot-319)

## About

Evolution API + Typebot gives you WhatsApp chatbots without writing code. Typebot is an open-source visual flow builder; Evolution API connects a WhatsApp number by scanning a QR code, like WhatsApp Web, with no Meta Business approval. Messages to your number start a Typebot flow, and its replies, buttons and media go back to the chat.

Evolution API is a Node.js service that keeps WhatsApp sessions open and exposes them as a REST API with a web manager. For each chat it calls Typebot's viewer, which runs your published flows. Typebot also has a builder app for editing flows, and both apps need PostgreSQL and Redis. Typebot signs users in with an emailed code and stores images in S3-compatible storage.

This template deploys the whole stack on Railway's private network: Evolution API with its own PostgreSQL and Redis, the Typebot builder and viewer with their own PostgreSQL and Redis, a Railway Bucket for uploads, and Mailpit to catch the sign-in emails. The Typebot integration is already turned on in Evolution API and set to the API that Typebot 3 uses.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| typebot-builder | `baptistearno/typebot-builder:3.19` | Web service |
| Evolution Redis | `redis:8.12` | Database |
| mailpit | `axllent/mailpit:v1.34` | Web service |
| files | `rclone/rclone:1.76.0` | Web service |
| Evolution Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Evolution API | `evoapicloud/evolution-api:v2.3.8` | Web service |
| Typebot Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| typebot-viewer | `baptistearno/typebot-viewer:3.19` | Web service |
| Typebot Redis | `redis:8.12` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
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
| `REDISHOST` | Evolution Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Evolution Redis | 6379 | Redis port |
| `REDISUSER` | Evolution Redis | default | Redis user |
| `REDIS_URL` | Evolution Redis | - | Private connection URL |
| `REDISPASSWORD` | Evolution Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Evolution Redis | (secret) | Redis password (generated) |
| `PORT` | mailpit | 8025 | Port of the Mailpit web page |
| `MP_UI_AUTH` | mailpit | - | Login for the Mailpit web page (auto-configured) |
| `MP_DATABASE` | mailpit | /data/mailpit.db | Keep caught emails on the volume |
| `MP_SMTP_AUTH` | mailpit | - | SMTP login Typebot uses (auto-configured) |
| `MP_MAX_MESSAGES` | mailpit | 500 | Keep at most this many emails |
| `MP_UI_BIND_ADDR` | mailpit | [::]:8025 | Web page address |
| `MAILPIT_PASSWORD` | mailpit | (secret) | Password for the Mailpit web page, user admin (generated) |
| `MP_SMTP_BIND_ADDR` | mailpit | [::]:1025 | SMTP address on the private network |
| `MP_SMTP_AUTH_ALLOW_INSECURE` | mailpit | true | Allow SMTP login without TLS on the private network |
| `PORT` | files | 8080 | Port the file server listens on |
| `BUCKET` | files | - | Railway Bucket name (auto-configured) |
| `RCLONE_S3_REGION` | files | - | Railway Bucket (auto-configured) |
| `RCLONE_S3_ENDPOINT` | files | - | Railway Bucket (auto-configured) |
| `RCLONE_S3_PROVIDER` | files | Other | S3-compatible storage |
| `RCLONE_S3_ACCESS_KEY_ID` | files | - | Railway Bucket (auto-configured) |
| `RCLONE_S3_SECRET_ACCESS_KEY` | files | (secret) | Railway Bucket (auto-configured) |
| `POSTGRES_DB` | Evolution Postgres | railway | Database name |
| `DATABASE_URL` | Evolution Postgres | - | Private connection URL |
| `POSTGRES_USER` | Evolution Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Evolution Postgres | (secret) | Postgres password (generated) |
| `TZ` | Evolution API | UTC | Time zone (the image defaults to America/Sao_Paulo) |
| `PORT` | Evolution API | 8080 | Port Evolution API listens on |
| `LANGUAGE` | Evolution API | en | Manager and message language |
| `LOG_LEVEL` | Evolution API | ERROR,WARN,INFO,LOG,WEBHOOKS | Log levels to print |
| `SERVER_URL` | Evolution API | - | Public URL of this service, used in webhooks and media links |
| `CORS_ORIGIN` | Evolution API | * | Allowed browser origins |
| `LOG_BAILEYS` | Evolution API | error | WhatsApp library log level |
| `SERVER_PORT` | Evolution API | - | Same as PORT |
| `SERVER_TYPE` | Evolution API | http | Plain HTTP inside Railway; Railway terminates TLS |
| `TYPEBOT_URL` | Evolution API | - | Public URL of the Typebot viewer (auto-configured). Paste it as the Typebot URL when you attach a bot; Evolution API itself does not read it |
| `DEL_INSTANCE` | Evolution API | false | Minutes before a disconnected instance is deleted; false keeps it |
| `CACHE_REDIS_URI` | Evolution API | - | Redis connection URL (private network) |
| `TYPEBOT_ENABLED` | Evolution API | true | Turn on the Typebot integration (Integrations > Typebot in the manager, /typebot/* in the API) |
| `DATABASE_PROVIDER` | Evolution API | postgresql | Database type |
| `TELEMETRY_ENABLED` | Evolution API | false | Send usage telemetry to the Evolution API project |
| `CACHE_LOCAL_ENABLED` | Evolution API | false | In-memory cache (off; Redis is used) |
| `CACHE_REDIS_ENABLED` | Evolution API | true | Use Redis for cache |
| `TYPEBOT_API_VERSION` | Evolution API | latest | Typebot chat API: latest = /api/v1/typebots/{id}/startChat (Typebot 2.x and 3.x). Keep latest |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Global API key (generated). Send it as the apikey header and use it to log in to the manager at /manager |
| `CACHE_REDIS_PREFIX_KEY` | Evolution API | evolution | Prefix for Redis keys |
| `DATABASE_CONNECTION_URI` | Evolution API | - | Postgres connection URL (private network) |
| `DATABASE_SAVE_DATA_CHATS` | Evolution API | true | Store chats |
| `DATABASE_SAVE_DATA_LABELS` | Evolution API | true | Store labels |
| `CACHE_REDIS_SAVE_INSTANCES` | Evolution API | false | Keep WhatsApp sessions in Postgres, not Redis |
| `DATABASE_SAVE_DATA_CONTACTS` | Evolution API | true | Store contacts |
| `DATABASE_SAVE_DATA_HISTORIC` | Evolution API | true | Store history synced from the phone |
| `DATABASE_SAVE_DATA_INSTANCE` | Evolution API | true | Store instances in Postgres |
| `DATABASE_SAVE_MESSAGE_UPDATE` | Evolution API | true | Store message status updates |
| `DATABASE_SAVE_DATA_NEW_MESSAGE` | Evolution API | true | Store new messages |
| `DATABASE_CONNECTION_CLIENT_NAME` | Evolution API | evolution | Name of this installation in the database |
| `AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES` | Evolution API | true | Show instances in fetchInstances |
| `POSTGRES_DB` | Typebot Postgres | railway | Database name |
| `DATABASE_URL` | Typebot Postgres | - | Private connection URL |
| `POSTGRES_USER` | Typebot Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Typebot Postgres | (secret) | Postgres password (generated) |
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
| `REDISHOST` | Typebot Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Typebot Redis | 6379 | Redis port |
| `REDISUSER` | Typebot Redis | default | Redis user |
| `REDIS_URL` | Typebot Redis | - | Private connection URL |
| `REDISPASSWORD` | Typebot Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Typebot Redis | (secret) | Redis password (generated) |

## Configuration

- **Start command:** `/bin/sh -c "export S3_ENDPOINT=${S3_ENDPOINT#https://} && exec ./builder-entrypoint.sh"`
- **Healthcheck:** `/signin`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/livez`
- **Start command:** `/bin/sh -c "echo ok | rclone rcat :s3:$BUCKET/public/healthz && exec rclone serve http :s3:$BUCKET/public --addr :$PORT --baseurl /public --read-only --disable-dir-list --disable-zip"`
- **Healthcheck:** `/public/healthz`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/`
- **Volume:** `/evolution/instances`
- **Start command:** `/bin/sh -c "export S3_ENDPOINT=${S3_ENDPOINT#https://} && exec ./viewer-entrypoint.sh"`
- **Healthcheck:** `/api/healthz`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --dir $RAILWAY_VOLUME_MOUNT_PATH"`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/evolution-api-23-typebot-319)
