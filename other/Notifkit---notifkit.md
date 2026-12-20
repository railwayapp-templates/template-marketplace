# Deploy Notifkit on Railway

Open Source, Self-hosted notification infrastructure

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/notifkit)

## About

notifkit is self-hosted notification infrastructure. One API call delivers to email, SMS, push and webhook, routed by each user's preferences, quiet hours and consent. This template deploys notifkit with Postgres and Redis, and sends email through any SMTP server you choose.

notifkit is a Node/TypeScript service made of an HTTP API and background workers (enricher, engine, delivery, scheduler, workflow, events, ai). Messages flow through Redis streams and are stored in Postgres. This template runs everything in a single container, which suits most workloads, and applies database migrations automatically on start. The app runs on Bun, validates its configuration at boot so a bad variable fails fast with a clear error, and shuts down gracefully so in-flight sends finish during redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| notifkit | [evaloote/notifkit-railwayapp-templates](https://github.com/evaloote/notifkit-railwayapp-templates) | Worker |
| Redis | `redis:8.12` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `HOST` | notifkit | 0.0.0.0 | Network interface to listen on. Keep 0.0.0.0 so Railway can reach the service. |
| `NODE_ENV` | notifkit | production | Runtime mode. Keep production; any other value makes notifkit try to start throwaway  Docker containers. |
| `REDIS_URL` | notifkit | - | Connection string of the Redis service in this template. Filled in automatically; the ?family=0 suffix enables Railway's IPv6 private network. Do not edit. |
| `SMTP_FROM` | notifkit | - | Default sender shown to recipients, e.g. Acme <notifications@yourdomain.com>. The address must be verified with your SMTP provider. |
| `SMTP_HOST` | notifkit | - | Hostname of your SMTP server, e.g. smtp.sendgrid.net, email-smtp.us-east-1.amazonaws.com or smtp.gmail.com. Required to send email. |
| `SMTP_PASS` | notifkit | - | Password or API key for your SMTP server. Stored as a secret. |
| `SMTP_PORT` | notifkit | - | SMTP port. Use 587 (STARTTLS) for most providers, or 465 with SMTP_SECURE set to true.  Default 587. |
| `SMTP_USER` | notifkit | (secret) | Username for your SMTP server. For many providers this is an API user or key ID, not your login email. |
| `PUBLIC_URL` | notifkit | - | Public HTTPS address of this service, used in unsubscribe links and provider webhooks. Filled in automatically; change only if you attach a custom domain. |
| `SMTP_SECURE` | notifkit | false | true for implicit TLS (port 465), false for STARTTLS (port 587). Default false. |
| `DATABASE_URL` | notifkit | - | Connection string of the Postgres service in this template. Filled in automatically; do not edit. |
| `ADMIN_API_KEY` | notifkit | (secret) | Generated for you. Bootstrap key used once to create your first project via POST  /v1/projects. Keep it secret; copy it from here after deploy. |
| `UNSUBSCRIBE_SECRET` | notifkit | (secret) | Generated for you. Signs unsubscribe links. Do not change or rotate it after deploy, or existing unsubscribe links will stop working. |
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

## Configuration

- **Healthcheck:** ` /ready`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH" --maxmemory-policy noeviction`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/notifkit)
