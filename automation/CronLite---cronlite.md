# Deploy CronLite on Railway

Deploy cron and scheduler

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cronlite)

## About

CronLite is a lightweight, self-hosted cron service for HTTP webhooks. Create a job with a cron expression and a URL, and CronLite calls it on schedule with HMAC-signed payloads, automatic retries and full execution history. It includes a REST API, an admin UI and a built-in MCP server, so AI agents can create and manage schedules.

This template deploys two services: CronLite, a small Go binary that typically uses 10–20 MiB of memory, and a Railway PostgreSQL database that stores jobs and execution history. On first boot CronLite creates its own schema, so there are no manual migration steps. After deploying, open `/admin/setup` on your service's domain, paste the generated `ADMIN_BOOTSTRAP_TOKEN` from the Variables tab, and create your first API key. Then delete the token variable and redeploy. Jobs can call public URLs or other services in the same project over Railway's private network. You can add replicas later: instances share the database, elect a leader and fail over automatically.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| djlord-it/cronlite:v1.7.0 | `ghcr.io/djlord-it/cronlite:v1.7.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATABASE_URL` | djlord-it/cronlite:v1.7.0 | - | Database connection |
| `ADMIN_ENABLED` | djlord-it/cronlite:v1.7.0 | true | Turns on the web admin UI at /admin. Set to false to run API-only. |
| `DISPATCH_MODE` | djlord-it/cronlite:v1.7.0 | db | How executions are dispatched. Keep “db” so you can run multiple replicas safely. |
| `MIGRATE_ON_START` | djlord-it/cronlite:v1.7.0 | true | Creates and upgrades the database schema automatically on boot. Keep true. |
| `RECONCILE_ENABLED` | djlord-it/cronlite:v1.7.0 | true | Recovers executions left in progress after a crash or restart. Keep true. |
| `ADMIN_COOKIE_SECURE` | djlord-it/cronlite:v1.7.0 | true | Marks admin session cookies as HTTPS-only. Keep true on Railway domains. |
| `ADMIN_BOOTSTRAP_TOKEN` | djlord-it/cronlite:v1.7.0 | (secret) | One-time token for /admin/setup to create your first API key. Auto-generated; copy it from the Variables tab, then delete this variable after setup and redeploy. |
| `WEBHOOK_ALLOWED_PRIVATE_SUFFIXES` | djlord-it/cronlite:v1.7.0 | .railway.internal | Private hostnames CronLite may call. “.railway.internal” lets jobs reach other services in this project; narrow it to exact service names for tighter security. Loopback and link-local stay blocked. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/cronlite)
