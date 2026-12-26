# Deploy Svix on Railway

Self-hosted webhooks service with retries and signing

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/svix-1)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/svix-1?utm_campaign=svix)

![Svix API docs](https://raw.githubusercontent.com/INAPP-Mobile/svix/main/assets/docs.png)

Svix is the open-source webhooks service (MIT) — your app makes one API call and Svix delivers signed webhooks to your customers' endpoints with automatic retries, delivery attempts, and replay. One click deploys the server with PostgreSQL and Redis companions, generated secrets, and nothing to type on the deploy form.

This template wraps the official upstream images, pinned by digest: `svix/svix-server` v1.107.1 (a single Rust binary), PostgreSQL 16, and Redis 7, wired over Railway private networking. Migrations run automatically on first boot.

What gets deployed:

- **svix** — API server + delivery worker, public domain, healthcheck `GET /api/v1/health`, built-in API reference at `/docs`
- **postgres** — applications, endpoints, messages, and delivery attempts, with its own volume; private networking only, no public domain
- **redis** — delivery queue + cache with AOF persistence and its own volume; private networking only, no public domain
- **Zero-field deploy form** — `SVIX_JWT_SECRET` and `SVIX_MAIN_SECRET` are generated 48-character secrets; companion wiring is automatic

Svix is API-first: there is no login page and no setup wizard. After deploying, read `SVIX_JWT_SECRET` from the svix service's Variables tab and mint a Bearer token with the short Python snippet in the repo README ("Get your API token"), then point any official Svix client library at your Railway domain. Keep the token secret — it is full admin access.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | [INAPP-Mobile/svix](https://github.com/INAPP-Mobile/svix) (root: redis) | Database |
| postgres | [INAPP-Mobile/svix](https://github.com/INAPP-Mobile/svix) (root: postgres) | Database |
| svix | [INAPP-Mobile/svix](https://github.com/INAPP-Mobile/svix) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `PG_PASSWORD` | svix | (secret) |
| `SVIX_JWT_SECRET` | svix | (secret) |
| `SVIX_MAIN_SECRET` | svix | (secret) |

## Configuration

- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/svix-1)
