# Deploy OpnForm on Railway

Form builder: surveys, file uploads, logic, webhooks, no response limits

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opnform-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opnform-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=opnform-server)

[OpnForm](https://github.com/OpnForm/OpnForm) is an open-source form builder: contact forms, surveys, applications and quizzes with file uploads, conditional logic, multi-step pages and webhooks, without a limit on forms or responses. This template runs OpnForm 2.9.0 (the official images, pinned) with its own private Postgres and Redis. Your account is created before the site opens.

- **Nobody else can claim it.** On a fresh OpnForm, whoever signs up first owns the instance. Here the first account is created from the service variables before the web server starts, and sign-up stays closed: new people need an invitation.
- **Four services.** OpnForm runs the API behind nginx, the queue worker and the scheduler, and holds the uploaded files on its volume. Client renders the pages. Postgres keeps forms and responses, Redis the queue and cache. Only OpnForm has a public address; the rest is on the private network.
- **Uploads stay private.** Files that people attach are stored on your volume and only handed out through signed links that expire.
- **Real visitor addresses.** OpnForm limits sign-ins, uploads and submissions per address. Behind Railway's proxy these limits count each visitor, not the proxy, and an address made up by the sender is ignored.
- **A clear page instead of a crash loop.** If the volume is missing, a variable is unusable, `APP_KEY` has changed or the database refuses the credentials, the service shows a page that says what to fix and touches nothing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:17.12-alpine` | Database |
| Client | [two-workspaces/opnform-server](https://github.com/two-workspaces/opnform-server) | Worker |
| OpnForm | [two-workspaces/opnform-server](https://github.com/two-workspaces/opnform-server) | Web service |
| Redis | `redis:8.12.2-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | opnform | Database name; leave as is. |
| `DATABASE_URL` | Postgres | - | Connection URL on the private network; leave as is. |
| `POSTGRES_USER` | Postgres | (secret) | Database user; leave as is. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. Set when the volume is empty; changing it here later doesn't change the database. |
| `PORT` | Client | 3000 | Port the page server listens on; leave as is. |
| `APP_URL` | Client | - | Public address from the OpnForm service; change it there. |
| `NUXT_API_SECRET` | Client | (secret) | Shared secret from the OpnForm service; leave as is. |
| `NUXT_PRIVATE_API_BASE` | Client | - | The API on the private network; leave as is. |
| `PORT` | OpnForm | 8080 | Port nginx listens on; Client and the public domain use it. Leave as is. |
| `APP_KEY` | OpnForm | - | Generated key that encrypts integration credentials and two-factor secrets. Keep a copy and never change it. |
| `APP_URL` | OpnForm | - | Public HTTPS address without a trailing slash. For a custom domain, enter that domain and redeploy this service and Client. |
| `DB_HOST` | OpnForm | - | Private address of Postgres; leave as is. |
| `ADMIN_NAME` | OpnForm | Admin | Name shown on your account; read once, when OpnForm installs. |
| `JWT_SECRET` | OpnForm | (secret) | Generated key that signs sign-ins. A new one signs everybody out. |
| `REDIS_HOST` | OpnForm | - | Private address of Redis; leave as is. |
| `ADMIN_EMAIL` | OpnForm | admin@example.com | Your sign-in email. Set your own before deploying; read once, when OpnForm installs. |
| `CLIENT_HOST` | OpnForm | - | Private address of the Client service; leave as is. |
| `DB_DATABASE` | OpnForm | - | Database name from Postgres; leave as is. |
| `DB_PASSWORD` | OpnForm | (secret) | Database password from Postgres; leave as is. |
| `DB_USERNAME` | OpnForm | (secret) | Database user from Postgres; leave as is. |
| `MAIL_MAILER` | OpnForm | log | log sends no email. Set smtp and add MAIL_HOST, MAIL_PORT, MAIL_USERNAME, MAIL_PASSWORD, MAIL_ENCRYPTION and MAIL_FROM_ADDRESS (Railway allows SMTP from the Pro plan). |
| `ADMIN_PASSWORD` | OpnForm | (secret) | Generated password for the first sign-in. Changing it here and redeploying sets a new password. |
| `REDIS_PASSWORD` | OpnForm | (secret) | Password from Redis; leave as is. |
| `FRONT_API_SECRET` | OpnForm | (secret) | Generated secret shared with the Client service, which reads it from here. |
| `IP_LOCATION_PROVIDER` | OpnForm | none | none keeps visitors' addresses here. internetdata or ipinfo (with IPINFO_TOKEN) sends them to that service to fill the country chart. |
| `OPNFORM_TELEMETRY_DISABLED` | OpnForm | true | true sends no usage statistics to OpnForm's makers. Set false to share them. |
| `REDIS_PASSWORD` | Redis | (secret) | Password, generated at deploy. |

## Configuration

- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB -c max_wal_size=256MB'`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/favicon.ico`
- **Healthcheck:** `/api/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/usr/share/nginx/html/storage`
- **Start command:** `/bin/sh -c 'rm -rf /data/lost+found; exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --dir /data --appendonly yes --save "" --maxmemory-policy noeviction'`
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, PHP, Dockerfile, HTML

[View on Railway →](https://railway.com/deploy/opnform-server)
