# Deploy Huginn on Railway

Self-hosted IFTTT alternative: agents watch the web and act

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/huginn-2)

## About

Huginn is a self-hosted IFTTT / Zapier: agents watch the web and act on your behalf. With 50,000+ stars, it covers RSS feeds, page scraping, price and weather tracking, webhooks and MQTT, and notifications by email, Slack, Telegram, or webhook — and agents can chain into each other or publish your own feeds and JSON endpoints.

What gets deployed:

- **huginn** — web UI (Puma); runs database migrations and seeds the admin account on first boot
- **huginn-worker** — threaded background worker that actually runs your agents
- **postgres** — PostgreSQL 16 companion, data on a Railway volume

The deploy form has two generated fields — a Rails secret and an admin password — and nothing else to fill in. On first boot the admin account (`admin` + your generated password) is created automatically, with 6 default example agents ready to try.

Three services from the official image (ghcr.io/huginn/huginn-single-process v2026.11.19, MIT). Railway's injected `PORT` is honored natively — Puma binds `0.0.0.0:$PORT` on every boot. The mailer domain is derived from the live public domain, and the healthcheck is `/` (unauthenticated, 200). All persistent state lives in Postgres; the app services are stateless, so agents, events, and users survive redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| huginn-worker | [INAPP-Mobile/huginn](https://github.com/INAPP-Mobile/huginn) | Worker |
| huginn | [INAPP-Mobile/huginn](https://github.com/INAPP-Mobile/huginn) | Web service |
| postgres | [INAPP-Mobile/huginn](https://github.com/INAPP-Mobile/huginn) (root: postgres) | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `APP_SECRET_TOKEN` | huginn-worker | (secret) |
| `DATABASE_PASSWORD` | huginn-worker | (secret) |
| `SEED_PASSWORD` | huginn | (secret) |
| `APP_SECRET_TOKEN` | huginn | (secret) |
| `DATABASE_PASSWORD` | huginn | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/huginn-2)
