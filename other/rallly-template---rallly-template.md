# Deploy rallly-template on Railway

Rallly meeting polls on Postgres. Share a link, let people vote.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rallly-template)

## About

This template provisions two services. **Rallly** runs the official lukevella/rallly image (v4.16.4, digest-pinned) as a Next.js server that listens on the Railway-injected port, applies Prisma migrations before each start, and answers the /api/status healthcheck. **Postgres** runs postgres:18-alpine with a persistent volume mounted at /var/lib/postgresql; its per-deployment password and private-network host are referenced by Rallly automatically, so no database wiring is manual. The Rallly public URL is derived from your Railway domain at boot — after attaching a custom domain, redeploy once (or set NEXT_PUBLIC_BASE_URL explicitly). Organizer sign-in uses one-time email codes, so SMTP variables (SMTP_HOST, SMTP_PORT, SMTP_SECURE, optional SMTP_USER/SMTP_PWD) must be added before the first login; poll participants never need accounts or SMTP. Sessions are encrypted with a per-deployment SECRET_PASSWORD; set it explicitly for sessions that survive redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Rallly | [lNamelessl/rallly-template](https://github.com/lNamelessl/rallly-template) | Web service |
| Postgres | `postgres:18-alpine@sha256:300ebd02c6d4de9ee27ad7f6855d5d21b4d3a4a5117767c1197d284c635d9736` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SECRET_PASSWORD` | Rallly | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`

**Category:** Other · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/rallly-template)
