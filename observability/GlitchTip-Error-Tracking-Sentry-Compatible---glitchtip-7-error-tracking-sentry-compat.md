# Deploy GlitchTip Error Tracking (Sentry-Compatible) on Railway

Sentry-compatible errors, performance and uptime monitoring.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/glitchtip-7-error-tracking-sentry-compat)

## About

GlitchTip is open-source (MIT) error tracking that accepts events from the Sentry SDKs, plus performance monitoring, uptime checks and logs. This community template runs GlitchTip 7 with PostgreSQL 18, Valkey for the task queue and cache, a Railway Bucket for uploaded source maps and debug files, and a superuser created on the first start.

GlitchTip speaks the Sentry protocol: point any Sentry SDK (JavaScript, Python, Go, PHP, Ruby, Java, .NET, mobile) at a GlitchTip DSN and errors arrive with stack traces, breadcrumbs and releases. Since version 7 it runs as one process per replica: a granian server that serves the web app and the ingest API and also works the task queue and the scheduler, so there is no separate worker to keep in step. Hosting it well still needs a database that survives redeploys, a broker, object storage for source maps, and an administrator account that exists before strangers find the sign-up page. This template wires all of that up, waits for Postgres before migrating, creates the first superuser from generated credentials, and keeps open sign-up off.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GlitchTip | [baranberkay96/glitchtip-railway](https://github.com/baranberkay96/glitchtip-railway) (branch: main) (root: /services/glitchtip) | Web service |
| Valkey | `valkey/valkey:9.2.0-alpine@sha256:c8e2d17498838af5d91e12eb7c11220b3434a7b7131a333e3af52ad5e0b80882` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | GlitchTip | 8000 | HTTP port of the web app, API and event ingest (public domain target and healthcheck). |
| `LOG_LEVEL` | GlitchTip | INFO | Log level. |
| `SECRET_KEY` | GlitchTip | (secret) | Django secret key (sessions, tokens). Changing it signs everyone out. |
| `VALKEY_URL` | GlitchTip | - | Valkey for cache and the task queue. |
| `DATABASE_URL` | GlitchTip | - | PostgreSQL over the private network. Migrations run on every start. |
| `GRANIAN_HOST` | GlitchTip | :: | Listen address (:: = IPv4 and IPv6, for apps sending events over the private network). |
| `GRANIAN_WORKERS` | GlitchTip | 1 | Server processes per replica. Each also runs task workers; raise with RAM, or add replicas. |
| `GLITCHTIP_DOMAIN` | GlitchTip | - | Public URL used in DSNs, links and e-mails. Change it when you add a custom domain. |
| `AWS_ACCESS_KEY_ID` | GlitchTip | - | Railway Bucket access key (uploaded source maps and debug files). |
| `AWS_DEFAULT_REGION` | GlitchTip | - | Railway Bucket region (read by boto3). |
| `DEFAULT_FROM_EMAIL` | GlitchTip | - | Sender address once e-mail is configured (see README: EMAIL_URL or an HTTP provider). |
| `AWS_S3_ENDPOINT_URL` | GlitchTip | - | Railway Bucket S3 endpoint. |
| `CSRF_TRUSTED_ORIGINS` | GlitchTip | - | Origins allowed to submit forms (comma-separated). Add your custom domain here too. |
| `AWS_SECRET_ACCESS_KEY` | GlitchTip | (secret) | Railway Bucket secret key. |
| `GLITCHTIP_ADMIN_EMAIL` | GlitchTip | admin@example.com | Login e-mail of the first superuser, created on the first start. Change it before deploying or later in Profile. |
| `AWS_STORAGE_BUCKET_NAME` | GlitchTip | - | Railway Bucket name. |
| `ENABLE_USER_REGISTRATION` | GlitchTip | false | false = only invited users can sign up. true = anyone who reaches the site can register. |
| `GLITCHTIP_ADMIN_PASSWORD` | GlitchTip | (secret) | Password of the first superuser (8-128 chars). Generated; read it here to log in. |
| `GLITCHTIP_RETENTION_DAYS` | GlitchTip | 90 | Delete events, transactions and logs older than this many days. |
| `ENABLE_ORGANIZATION_CREATION` | GlitchTip | false | false = only superusers create organizations. |
| `GLITCHTIP_ADMIN_RESET_PASSWORD` | GlitchTip | (secret) | true = on the next start, set the password of GLITCHTIP_ADMIN_EMAIL to GLITCHTIP_ADMIN_PASSWORD. Set back to false afterwards. |
| `REDISHOST` | Valkey | - | Private hostname of Valkey. |
| `REDISPORT` | Valkey | 6379 | Valkey port. |
| `REDISUSER` | Valkey | default | Valkey user. |
| `REDIS_URL` | Valkey | - | Private connection URL used by GlitchTip (cache and task queue). |
| `REDISPASSWORD` | Valkey | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Valkey | (secret) | Valkey password (generated). |
| `POSTGRES_DB` | Postgres | railway | Database created on the first start. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by GlitchTip. |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated). |

## Configuration

- **Healthcheck:** `/_health/`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh valkey-server --requirepass $REDIS_PASSWORD --appendonly yes --save 60 1 --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Observability · **Tags:** glitchtip, sentry, error-tracking, apm, uptime-monitoring · **Languages:** Python, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/glitchtip-7-error-tracking-sentry-compat)
