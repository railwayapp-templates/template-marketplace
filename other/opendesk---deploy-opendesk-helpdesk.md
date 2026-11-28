# Deploy opendesk on Railway

Open-source helpdesk: shared inbox, live chat, help center, AI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-opendesk-helpdesk)

## About

This independent packaging template deploys the opendesk stack: the web app and API with embedded NATS, a separate realtime gateway for live updates, and pgvector PostgreSQL 17. It is not an official or endorsed listing.

Running opendesk on Railway means your tickets, customer messages, mailbox credentials and help center content live in a Postgres database and attachment volume that you own.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| opendesk | `ghcr.io/onepush-dev/opendesk:v0.4.7` | Web service |
| realtime | `ghcr.io/onepush-dev/opendesk-realtime:v0.4.7` | Web service |
| Postgres | `pgvector/pgvector:0.8.7-pg17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `API_URL` | opendesk | - | Public HTTPS address of the opendesk API (this service's domain) |
| `APP_URL` | opendesk | - | Public HTTPS address of the opendesk web app, used in emails and links |
| `SITE_URL` | opendesk | - | Public site address shown in links and the help center |
| `MAIL_FROM` | opendesk | - | Sender name and address for platform email once SMTP or SES is configured |
| `NATS_TOKEN` | opendesk | (secret) | Token the realtime gateway uses to join opendesk's embedded NATS (generated, 48 chars) |
| `AUTH_SECRET` | opendesk | (secret) | Secret that signs every opendesk login and socket token, shared with realtime (generated, 64 chars) |
| `GATEWAY_URL` | opendesk | - | Public WebSocket URL of the realtime gateway handed to browsers and the widget |
| `CORS_ORIGINS` | opendesk | - | Browser origins allowed to call the API (the app's own domain) |
| `DATABASE_URL` | opendesk | - | Connection string to the bundled pgvector Postgres 17 service |
| `INBOUND_SECRET` | opendesk | (secret) | Secret required by POST /v1/inbound/email for mail forwarded by a worker or relay (generated) |
| `CREDENTIALS_KEY` | opendesk | (secret) | 32-byte hex key that encrypts stored mailbox passwords and webhook secrets; keep it safe (generated) |
| `NATS_URL` | realtime | - | Private-network address of opendesk's embedded NATS server |
| `PHX_HOST` | realtime | - | Public hostname of the realtime gateway |
| `NATS_TOKEN` | realtime | (secret) | Same NATS token as opendesk, to subscribe to live events |
| `AUTH_SECRET` | realtime | (secret) | Same signing secret as opendesk, so the gateway can verify socket tokens |
| `CHECK_ORIGINS` | realtime | - | Browser origin allowed to open agent sockets (the opendesk app domain) |
| `SECRET_KEY_BASE` | realtime | (secret) | Phoenix secret for the realtime gateway (generated, 86 chars) |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for the postgres superuser (generated, 32 chars) |

## Configuration

- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-opendesk-helpdesk)
