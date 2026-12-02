# Deploy Instance on Railway

Self-hosted light version Instagram automation and sales CRM platform.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/instance-open-source-sales-crm-and-insta)

## About

Instance is a complete open-source Instagram sales automation engine and social CRM. Built for creators, coaches, e-commerce brands, and sales agencies, Instance automates comment-to-DM funnels, story replies, icebreakers, and lead qualification with zero contact limits, zero software subscription fees, and 100% data ownership in your own infrastructure.

Deploying Instance on Railway launches an enterprise-ready, multi-tenant microservices architecture orchestrated through Docker. The deployment provisions a Next.js 16 web dashboard (`web`), a NestJS REST API server (`api`), and a high-throughput background worker service (`workers`) powered by BullMQ queues. State is managed via a dedicated PostgreSQL database and a Redis instance for distributed locks and queue scheduling. Railway manages container health, builds, SSL provisioning, and private networking automatically. Database migrations execute seamlessly before startup via Prisma, ensuring a zero-downtime, production-grade deployment ready to handle high-volume Instagram webhooks and conversations.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| api | [Instance-sale/instance](https://github.com/Instance-sale/instance) | Web service |
| web | [Instance-sale/instance](https://github.com/Instance-sale/instance) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| workers | [Instance-sale/instance](https://github.com/Instance-sale/instance) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Internal Redis hostname. |
| `REDISPORT` | Redis | 6379 | Redis server port (default 6379). |
| `REDISUSER` | Redis | default | Redis username (default). |
| `REDIS_URL` | Redis | - | Full Redis connection URL with credentials. |
| `REDISPASSWORD` | Redis | (secret) | Redis authentication password. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis authentication password. |
| `PORT` | api | 4000 | HTTP port for NestJS API server (default 4000). |
| `API_URL` | api | - | Public or private URL for NestJS backend API. |
| `NODE_ENV` | api | production | Node environment mode (production or development). |
| `REDIS_URL` | api | - | Redis connection URL for BullMQ queues and rate limiting. |
| `DIRECT_URL` | api | - | Direct non-pooled PostgreSQL URL for Prisma migrations. |
| `EMAIL_FROM` | api | - | Sender email address for transactional emails. |
| `CRON_SECRET` | api | (secret) | Bearer token protecting scheduled background cron trigger endpoints. |
| `DATABASE_URL` | api | - | PostgreSQL connection URL for Prisma database queries. |
| `R2_ACCOUNT_ID` | api | - | Cloudflare R2 storage account ID . |
| `R2_PUBLIC_URL` | api | - | Public CDN domain for Cloudflare R2 media assets . |
| `R2_BUCKET_NAME` | api | - | Cloudflare R2 bucket name . |
| `NEXTAUTH_SECRET` | api | (secret) | Strong random encryption secret for NextAuth JWT tokens. |
| `INSTAGRAM_APP_ID` | api | - | Meta App ID from developers.facebook.com. |
| `R2_ACCESS_KEY_ID` | api | - | Cloudflare R2 storage access key ID . |
| `EMAIL_SERVER_HOST` | api | smtp.gmail.com | SMTP mail server hostname (e.g. smtp.gmail.com). |
| `EMAIL_SERVER_PORT` | api | 465 | SMTP mail server port (default 465). |
| `EMAIL_SERVER_USER` | api | (secret) | SMTP authentication email username. |
| `INSTAGRAM_BASE_URL` | api | https://graph.instagram.com | Base URL for Instagram Graph API (https://graph.instagram.com). |
| `NEXT_PUBLIC_API_URL` | api | - | Public URL of the API server (e.g. https://${{api.RAILWAY_PUBLIC_DOMAIN}}). |
| `NEXT_PUBLIC_APP_URL` | api | - | Public URL of the web dashboard (e.g. https://${{web.RAILWAY_PUBLIC_DOMAIN}}). |
| `INSTAGRAM_APP_SECRET` | api | (secret) | Meta App Secret from developers.facebook.com. |
| `R2_SECRET_ACCESS_KEY` | api | (secret) | Cloudflare R2 storage secret access key . |
| `EMAIL_SERVER_PASSWORD` | api | (secret) | SMTP authentication email or app password. |
| `INSTAGRAM_REDIRECT_URI` | api | - | OAuth callback URL (https://${{web.RAILWAY_PUBLIC_DOMAIN}}/api/instagram/callback). |
| `INSTAGRAM_GRAPH_API_BASE` | api | https://graph.facebook.com/v21.0 | Base URL for Facebook Graph API (https://graph.facebook.com/v21.0). |
| `META_WEBHOOK_VERIFY_TOKEN` | api | (secret) | Secret verification token for Meta webhook subscription challenge. |
| `PORT` | web | 3000 | HTTP port for Next.js web dashboard (default 3000). |
| `HOSTNAME` | web | 0.0.0.0 | Host binding address (0.0.0.0). |
| `NODE_ENV` | web | production | Node environment mode (production). |
| `EMAIL_FROM` | web | - | From address for transactional authentication emails. |
| `NEXTAUTH_URL` | web | - | Canonical NextAuth base URL (matching NEXT_PUBLIC_APP_URL). |
| `NEXTAUTH_SECRET` | web | (secret) | Shared random encryption secret for NextAuth JWT session tokens. |
| `GOOGLE_CLIENT_ID` | web | - | Google OAuth Client ID for Google login (optional). |
| `EMAIL_SERVER_HOST` | web | - | mail server hostname for magic link authentication emails. |
| `EMAIL_SERVER_PORT` | web | - | SMTP mail server port (default 587). |
| `EMAIL_SERVER_USER` | web | (secret) | SMTP authentication email username. |
| `NEXT_PUBLIC_API_URL` | web | - | Public URL of the backend API server. |
| `NEXT_PUBLIC_APP_URL` | web | - | Public URL of the web application. |
| `GOOGLE_CLIENT_SECRET` | web | (secret) | Google OAuth Client Secret for Google login (optional). |
| `NEXT_PUBLIC_BASE_URL` | web | - | Public base domain of the web application. |
| `EMAIL_SERVER_PASSWORD` | web | (secret) | SMTP authentication email password. |
| `POSTGRES_DB` | Postgres | railway | Initial database name. |
| `DATABASE_URL` | Postgres | - | Full PostgreSQL connection URL with credentials. |
| `POSTGRES_USER` | Postgres | (secret) | Initial database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Initial database password. |
| `NODE_ENV` | workers | production | Node environment mode (production). |
| `REDIS_URL` | workers | - | Redis connection URL for BullMQ job queue consumption. |
| `DIRECT_URL` | workers | - | Direct non-pooled PostgreSQL URL for Prisma. |
| `DATABASE_URL` | workers | - | PostgreSQL connection URL for worker database operations. |
| `NEXTAUTH_SECRET` | workers | (secret) | Shared authentication encryption secret. |
| `INSTAGRAM_BASE_URL` | workers | https://graph.instagram.com | Base URL for Instagram Graph API (https://graph.instagram.com). |
| `INSTAGRAM_GRAPH_API_BASE` | workers | https://graph.facebook.com/v21.0 | Base URL for Facebook Graph API (https://graph.facebook.com/v21.0). |
| `META_SEND_RATE_LIMIT_PER_SEC` | workers | 5 | Maximum outbound direct messages sent per second (default 5). |
| `META_MEDIA_RATE_LIMIT_PER_SEC` | workers | 2 | Maximum media messages sent per second (default 2). |
| `META_THREAD_PACING_MIN_INTERVAL_SEC` | workers | 2 | Minimum interval in seconds between messages to the same user (default 2). |
| `META_CONVERSATION_RATE_LIMIT_PER_SEC` | workers | 3 | Maximum new conversation threads initiated per second (default 3). |
| `META_LIVE_COMMENT_RATE_LIMIT_PER_SEC` | workers | 5 | Maximum comment replies posted per second (default 5). |
| `META_COMMENT_REPLY_RATE_LIMIT_PER_HOUR` | workers | 60 | Maximum public comment replies per hour per account (default 60). |
| `META_PRIVATE_REPLY_RATE_LIMIT_PER_HOUR` | workers | 60 | Maximum private DM replies to comments per hour per account (default 60). |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation · **Languages:** TypeScript, CSS, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/instance-open-source-sales-crm-and-insta)
