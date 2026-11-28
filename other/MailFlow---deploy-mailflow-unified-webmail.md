# Deploy MailFlow on Railway

Unified webmail for all your IMAP accounts in one inbox

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-mailflow-unified-webmail)

## About

This template deploys MailFlow, a self-hosted unified webmail client, as independent community packaging of maathimself/mailflow v4.5.1 (AGPL-3.0). It is not affiliated with or endorsed by MailFlow.

MailFlow is a self-hosted unified webmail, so your mail and app state stay under your control. Mail stays on the IMAP and SMTP servers you connect.

Railway handles the plumbing: the services share a private network, the frontend terminates HTTPS at the edge, and the Postgres volume is attached at /var/lib/postgresql.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| backend | `ghcr.io/onepush-dev/mailflow-backend:4.5.1` | Worker |
| frontend | `ghcr.io/onepush-dev/mailflow-frontend:4.5.1` | Web service |
| postgres | `postgres:16-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `APP_URL` | backend | - | Public HTTPS address of the frontend, used for CORS, WebSocket origin checks and links; update it if you add a custom domain |
| `DB_HOST` | backend | - | Private hostname of the bundled Postgres service |
| `DB_PASSWORD` | backend | (secret) | Password for the bundled Postgres, referenced from that service |
| `FRONTEND_URL` | backend | - | Same public frontend address as APP_URL |
| `ENCRYPTION_KEY` | backend | - | Generated 64-hex key that encrypts stored mail passwords and OAuth tokens; never change it after accounts are added |
| `SESSION_SECRET` | backend | (secret) | Generated secret that signs session cookies (at least 32 characters) |
| `BACKEND_HOST` | frontend | - | Private hostname of the backend service that Caddy proxies /api and WebSocket traffic to |
| `POSTGRES_PASSWORD` | postgres | (secret) | Generated Postgres superuser password |

## Configuration

- **Healthcheck:** `/api/health`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-mailflow-unified-webmail)
