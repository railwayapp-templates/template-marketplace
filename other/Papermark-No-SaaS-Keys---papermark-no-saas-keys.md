# Deploy Papermark (No SaaS Keys) on Railway

Open-source DocSend: share PDFs with page-by-page analytics, no SaaS keys

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/papermark-no-saas-keys)

## About

Papermark is an open-source alternative to DocSend. Upload a PDF, share it as a link, and see who opened it and how long they spent on every page. This template runs the whole thing on Railway: no Vercel, Trigger.dev, Tinybird or Upstash accounts, and no API keys to collect before your first deploy.

Upstream Papermark is built for Vercel plus five hosted services: Trigger.dev for background jobs, Tinybird for analytics, Upstash for Redis and queues, and Vercel Blob or S3 for files. This template builds Papermark from source with small patches so all of that runs inside your Railway project:

- **Background jobs** (rendering PDF pages, notifications, exports) run inside the Papermark service.
- **Page analytics** are stored in the same Postgres database.
- **Redis** sits behind serverless-redis-http, the REST proxy Upstash publishes for plain Redis.
- **Documents** go to a private Railway bucket and are served through short-lived signed URLs.

You sign in with an admin email and a generated password, so the app works before you configure any email provider.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.11` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| papermark | `ghcr.io/hmseeb/papermark-railway:bb93cfd-r4` | Web service |
| redis-http | `hiett/serverless-redis-http:0.0.10` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated per deploy. |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot. |
| `DATABASE_URL` | Postgres | - | Connection string used by Papermark. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated per deploy. |
| `PORT` | papermark | 3000 | Port Next.js listens on and the public domain targets. |
| `EMAIL_FROM` | papermark | - | Optional. Sender for all email, e.g. Papermark <docs@yourdomain.com> on a domain verified in Resend. |
| `ADMIN_EMAIL` | papermark | - | Your email address. You sign in with it and ADMIN_PASSWORD. |
| `ADMIN_PASSWORD` | papermark | (secret) | Password for ADMIN_EMAIL, generated per deploy. Delete it to turn password sign-in off once email sign-in works. |
| `RESEND_API_KEY` | papermark | (secret) | Optional. Resend API key for sign-in links, invites and view notifications. |
| `NEXTAUTH_SECRET` | papermark | (secret) | Signs session tokens. |
| `GOOGLE_CLIENT_ID` | papermark | - | Optional. Google OAuth client id for Sign in with Google. |
| `INTERNAL_API_KEY` | papermark | (secret) | Authenticates the app's internal API calls to itself. |
| `REVALIDATE_TOKEN` | papermark | (secret) | Authenticates page revalidation after a document changes. |
| `POSTGRES_PRISMA_URL` | papermark | - | Database connection (Prisma). |
| `GOOGLE_CLIENT_SECRET` | papermark | (secret) | Optional. Google OAuth client secret. |
| `UPSTASH_REDIS_REST_URL` | papermark | - | Upstash-compatible REST endpoint (serverless-redis-http). |
| `UPSTASH_REDIS_REST_TOKEN` | papermark | (secret) | Token for the REST endpoint. |
| `NEXT_PRIVATE_UPLOAD_BUCKET` | papermark | - | Bucket that stores uploaded documents and rendered pages. |
| `NEXT_PRIVATE_UPLOAD_REGION` | papermark | - | Bucket region. |
| `NEXT_PRIVATE_ARCHIVE_BUCKET` | papermark | - | Bucket for data-room freeze archives (same bucket). |
| `NEXT_PRIVATE_UPLOAD_ENDPOINT` | papermark | - | Bucket S3 endpoint. |
| `UPSTASH_REDIS_REST_LOCKER_URL` | papermark | - | Upload lock store (same Redis). |
| `POSTGRES_PRISMA_URL_NON_POOLING` | papermark | - | Direct database connection used by migrations. |
| `UPSTASH_REDIS_REST_LOCKER_TOKEN` | papermark | (secret) | Token for the upload lock store. |
| `NEXT_PRIVATE_VERIFICATION_SECRET` | papermark | (secret) | Signs email verification links. |
| `NEXT_PRIVATE_SLACK_ENCRYPTION_KEY` | papermark | - | Encrypts Slack tokens if you connect the Slack integration. |
| `NEXT_PRIVATE_UPLOAD_ACCESS_KEY_ID` | papermark | - | Bucket access key. |
| `NEXT_PRIVATE_DOCUMENT_PASSWORD_KEY` | papermark | (secret) | Encrypts link passwords. Do not change after links exist. |
| `NEXT_PRIVATE_UNSUBSCRIBE_JWT_SECRET` | papermark | (secret) | Signs unsubscribe links in notification emails. |
| `NEXT_PRIVATE_UPLOAD_SECRET_ACCESS_KEY` | papermark | (secret) | Bucket secret key. |
| `SRH_MODE` | redis-http | env | Read the single Redis connection from the variables below. |
| `SRH_TOKEN` | redis-http | (secret) | Bearer token clients must present. |
| `SRH_CONNECTION_STRING` | redis-http | - | Redis behind the proxy. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/papermark-no-saas-keys)
