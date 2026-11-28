# Deploy OpenReply on Railway

ManyChat alternative: someone comments LINK, your DM goes out.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openreply-1)

## About

OpenReply is the open-source ManyChat alternative for Instagram comment-to-DM automation. Someone comments `LINK` on your reel, and a DM with your link goes out automatically. It watches your posts, matches keywords you set, and runs the whole flow — dashboard, worker, scheduler — on infrastructure you control.

Hosting OpenReply takes one app service beside managed PostgreSQL and Redis. The app runs three processes in one container: the Next.js web app on port `3000`, the DM worker, and the scheduler that keeps tokens and comment watchers alive. Migrations apply on every start, before the processes launch. Sign-in is an emailed magic link — bring a Resend key or your own SMTP. The health endpoint checks the database, the queue, and a worker heartbeat — a passing check means your automations are actually running. Most deployments silently omit the scheduler; without it the Instagram token expires and every automation stops without an error.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| openreply | [diwennee/openreply](https://github.com/diwennee/openreply) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | openreply | 3000 | Auto-set. Do not change - the web app and the in-container scheduler both use it. |
| `REDIS_URL` | openreply | - | Auto-set from the Redis service. Do not edit. |
| `EMAIL_FROM` | openreply | OpenReply <login@yourdomain.com> | FILL IN: the sender shown in magic-link emails. Use a domain you have verified in Resend; Resend's test sender is onboarding@resend.dev until you verify one. |
| `CRON_SECRET` | openreply | (secret) | Auto-generated at deploy. Leave as is. |
| `DATABASE_URL` | openreply | - | Auto-set from the PostgreSQL service. Do not edit. |
| `NEXTAUTH_URL` | openreply | - | Auto-set at deploy from your public domain. Do not edit. |
| `CRON_BASE_URL` | openreply | http://127.0.0.1:3000 | Fixed. The scheduler calls the web app on loopback inside the same container. Do not change. |
| `ALLOWED_EMAILS` | openreply | you@example.com | FILL IN: your own email address. Only these addresses (comma-separated) can request magic links - keep the placeholder and anyone who finds the URL gets their own workspace. |
| `ENCRYPTION_KEY` | openreply | - | Auto-generated at deploy. Leave as is - never change it on a live instance or stored Instagram credentials become unreadable. |
| `RESEND_API_KEY` | openreply | (secret) | FILL IN before first sign-in: create a free account at resend.com, open API Keys, and paste the key here (it starts with re_). Deploys fine empty - only the magic-link email needs it. Prefer your own SMTP? Leave this empty and add EMAIL_SERVER="smtps://user:password@smtp.example.com:465" instead. |
| `NEXTAUTH_SECRET` | openreply | (secret) | Auto-generated at deploy. Leave as is. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/bash -c 'npm run db:migrate && npm run start & npm run worker & sh scripts/cron.sh & wait -n'`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation · **Languages:** TypeScript, CSS, Dockerfile, Shell, JavaScript

[View on Railway →](https://railway.com/deploy/openreply-1)
