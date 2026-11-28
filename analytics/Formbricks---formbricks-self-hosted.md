# Deploy Formbricks on Railway

Self-host Formbricks — surveys, NPS, CSAT, responses stay in your Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/formbricks-self-hosted)

## About

Formbricks is an open-source survey and experience management platform — a self-hosted alternative to Typeform, Qualtrics and SurveyMonkey. Build link surveys, in-app and website surveys, NPS and CSAT programmes, and read the results with no per-response ceiling. This template deploys the full v5 stack, Hub included, with every secret generated once and held stable, so the setup wizard is the first thing you see rather than a migration error.

Formbricks v5 is a materially different deployment from v4, and most self-hosting guidance online still describes v4. That gap is where the failures live.

**A three-service stack is a v4 stack.** Formbricks Hub became mandatory for self-hosted v5. Deploy the old app-plus-Postgres-plus-Redis shape, let it pull a `latest` tag that now resolves to v5, and the app starts but cannot do the work the Hub handles. Match architecture to version and pin the tag — Formbricks' own README template broke on this, with users hitting missing-tag errors on both the app and database image.

**Five secrets, all of which must survive redeploys.** `NEXTAUTH_SECRET`, `ENCRYPTION_KEY`, `CRON_SECRET`, `HUB_API_KEY` and `CUBEJS_API_SECRET` are each 32-byte hex, and they fail differently: a changed `ENCRYPTION_KEY` makes 2FA secrets and stored integration credentials undecryptable, while a changed `HUB_API_KEY` silently severs the app from the Hub.

**Without SMTP you have no way back into your own instance.** The setup wizard creates the first admin account without email, so the deploy looks complete. Password reset, verification, invitations and notifications all need SMTP, and you learn that the day someone is locked out. Add `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` and `MAIL_FROM` before inviting anyone.

**Behind Railway's proxy, every request looks like one IP.** Formbricks reads the client address from forwarded headers, and `TRUSTED_PROXY_HOP_COUNT` says how many proxies to trust. Leave it unset and rate limiting, audit logs and response de-duplication all attribute traffic to the proxy rather than real visitors — a correctness problem that never announces itself.

**File-upload answers need object storage.** Questions that accept files write to local storage by default, which on Railway means a container layer replaced on the next deploy. Configure object storage before publishing a survey with a file question, not after the uploads vanish.

Typical cost: **~$25–40/month** for the full six-service v5 stack at $10/GB/month RAM, $20/vCPU/month CPU and $0.15/GB/month volumes. Formbricks itself is free and open source, with no cap on responses.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hub | `ghcr.io/formbricks/hub` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| cube | [gridalpha/formbricks-railway](https://github.com/gridalpha/formbricks-railway) | Worker |
| Redis | `redis:8.2` | Database |
| hub-worker | `ghcr.io/formbricks/hub` | Worker |
| formbricks | `ghcr.io/formbricks/formbricks` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | hub | 8080 | Port the Hub API listens on inside the project. Leave it at 8080. |
| `API_KEY` | hub | (secret) | Same Hub API key as the formbricks service, referenced automatically. |
| `LOG_LEVEL` | hub | info | How much Formbricks writes to the logs (info). Use debug when troubleshooting. |
| `LOG_FORMAT` | hub | json | Writes logs as JSON lines. |
| `DATABASE_URL` | hub | - | Postgres connection string from the Postgres service, filled in automatically over the private network. |
| `DATABASE_MAX_CONNS` | hub | 15 | Most Postgres connections the Hub opens. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | cube | 4000 | Port the Cube analytics API listens on inside the project. Leave it at 4000. |
| `CUBEJS_DB_HOST` | cube | - | Private address of the Postgres service, filled in automatically. |
| `CUBEJS_DB_NAME` | cube | - | Postgres database name from the Postgres service, filled in automatically. |
| `CUBEJS_DB_PASS` | cube | - | Postgres password from the Postgres service, filled in automatically. |
| `CUBEJS_DB_PORT` | cube | - | Postgres port from the Postgres service, filled in automatically. |
| `CUBEJS_DB_TYPE` | cube | postgres | Database Cube reads from; postgres. |
| `CUBEJS_DB_USER` | cube | (secret) | Postgres user from the Postgres service, filled in automatically. |
| `CUBEJS_API_SECRET` | cube | (secret) | Same Cube secret as the formbricks service, referenced automatically. |
| `CUBEJS_JWT_ISSUER` | cube | formbricks-web | Issuer that request tokens must carry; matches the formbricks service. |
| `CUBEJS_JWT_AUDIENCE` | cube | formbricks-cube | Audience that request tokens must carry; matches the formbricks service. |
| `CUBEJS_EXTERNAL_DEFAULT` | cube | false | Keeps pre-aggregations in Postgres instead of an external store. |
| `CUBEJS_DEFAULT_API_SCOPES` | cube | meta,data | Cube endpoints that are switched on: meta and data only. |
| `CUBEJS_CACHE_AND_QUEUE_DRIVER` | cube | memory | Keeps Cube's cache and queue in memory, fine for one instance. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `API_KEY` | hub-worker | (secret) | Same Hub API key as the formbricks service, so the worker can call it. |
| `LOG_LEVEL` | hub-worker | info | How much Formbricks writes to the logs (info). Use debug when troubleshooting. |
| `LOG_FORMAT` | hub-worker | json | Writes the worker's logs as JSON lines. |
| `DATABASE_URL` | hub-worker | - | Postgres connection string from the Postgres service, filled in automatically over the private network. |
| `PORT` | formbricks | 3000 | Port Formbricks listens on inside the container; the Railway domain points here. Leave it at 3000. |
| `LOG_LEVEL` | formbricks | info | How much Formbricks writes to the logs (info). Use debug when troubleshooting. |
| `REDIS_URL` | formbricks | - | Redis connection string from the Redis service, filled in automatically over the private network. |
| `S3_REGION` | formbricks | - | Region of the uploads bucket, filled in automatically. |
| `WEBAPP_URL` | formbricks | - | Public address of Formbricks used in survey links and emails. |
| `CRON_SECRET` | formbricks | (secret) | Generated key that protects Formbricks' scheduled-job endpoints. |
| `HUB_API_KEY` | formbricks | (secret) | Generated key the hub services use to talk to Formbricks. |
| `HUB_API_URL` | formbricks | http://hub.railway.internal:8080 | Private address of the hub service. |
| `DATABASE_URL` | formbricks | - | Postgres connection string from the Postgres service, filled in automatically over the private network. |
| `NEXTAUTH_URL` | formbricks | - | Address the sign-in system redirects back to: the Railway domain. |
| `NODE_OPTIONS` | formbricks | --max-old-space-size=2048 | Node.js flags; raises the memory limit to 2 GB. |
| `S3_ACCESS_KEY` | formbricks | - | Access key ID of the uploads bucket, filled in automatically. |
| `S3_SECRET_KEY` | formbricks | (secret) | Secret key of the uploads bucket, filled in automatically. |
| `CUBEJS_API_URL` | formbricks | http://cube.railway.internal:4000 | Private address of the cube analytics service. |
| `ENCRYPTION_KEY` | formbricks | - | Generated key that encrypts sensitive data. Never change it once in use. |
| `S3_BUCKET_NAME` | formbricks | - | Bucket where survey uploads are stored. |
| `NEXTAUTH_SECRET` | formbricks | (secret) | Generated key that signs login sessions. Keep it unchanged. |
| `S3_ENDPOINT_URL` | formbricks | - | Endpoint of the formbricks-uploads bucket, filled in automatically. |
| `SESSION_MAX_AGE` | formbricks | 604800 | How long a login lasts, in seconds (604800 is 7 days). |
| `AUDIT_LOG_ENABLED` | formbricks | 1 | Records admin actions in an audit log, using Redis. |
| `CUBEJS_API_SECRET` | formbricks | (secret) | Generated key that signs requests to the Cube service. |
| `CUBEJS_JWT_ISSUER` | formbricks | formbricks-web | Issuer name put on tokens sent to the cube service. |
| `CUBEJS_JWT_AUDIENCE` | formbricks | formbricks-cube | Audience name put on tokens sent to the cube service. |
| `S3_FORCE_PATH_STYLE` | formbricks | 1 | Uses bucket-in-path URLs, which Railway buckets need. |
| `PASSWORD_RESET_DISABLED` | formbricks | (secret) | Password reset emails are off. Set to 0 after you add SMTP settings. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/formbricks-self-hosted)
