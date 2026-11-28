# Deploy Deploy Hoppscotch Bruno Alternative on Railway

Shared API workspace compared with git-first Bruno

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-hoppscotch-bruno-alternative)

## About

This template runs Hoppscotch 2026.9.0 with Postgres 18.6 on Railway: a server-backed API workspace with team collections, real-time sync and an admin dashboard. It is for teams weighing that against Bruno's offline .bru files in git.

Self hosting keeps collections, environments and run history on infrastructure you control, and this template runs the Hoppscotch 2026.9.0 all-in-one container plus Postgres 18.6.

Railway handles the domain, TLS, health checks, restarts and database wiring, so you skip Docker and Caddy setup and start in /admin. Bruno stays local by design; pick it when git is your sync layer.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Hoppscotch | `hoppscotch/hoppscotch:2026.9.0@sha256:3160f5b3acf49478552a66a0785ee6c75f64311066f149f7d946fbd540f8388d` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:fcc6686a3f4f1962fe4ed77a15884553b7bd611ae1cea3204687968c5c09d517` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Hoppscotch | 8080 | Internal backend port that Caddy proxies /backend to; keep 8080 |
| `TRUST_PROXY` | Hoppscotch | true | Use X-Forwarded-For client IPs behind Railway's proxy |
| `DATABASE_URL` | Hoppscotch | - | Postgres connection string (Railway Postgres, private network) |
| `VITE_BASE_URL` | Hoppscotch | - | Public URL of the Hoppscotch web app |
| `VITE_ADMIN_URL` | Hoppscotch | - | Public URL of the admin dashboard |
| `DATA_ENCRYPTION_KEY` | Hoppscotch | - | 32-char key that encrypts secrets stored in the database; never change after first boot |
| `VITE_BACKEND_WS_URL` | Hoppscotch | - | GraphQL WebSocket endpoint for live sync |
| `WHITELISTED_ORIGINS` | Hoppscotch | - | Allowed CORS and desktop-app origins |
| `VITE_BACKEND_API_URL` | Hoppscotch | - | REST API base URL (also used for OAuth callbacks) |
| `VITE_BACKEND_GQL_URL` | Hoppscotch | - | GraphQL API endpoint used by the frontends |
| `VITE_SHORTCODE_BASE_URL` | Hoppscotch | - | Base URL for shared request links |
| `ENABLE_SUBPATH_BASED_ACCESS` | Hoppscotch | true | Serve app at /, admin at /admin and API at /backend on one domain |
| `WEBAPP_SERVER_SIGNING_SECRET` | Hoppscotch | (secret) | Seed for the desktop-app bundle signing key, stable across redeploys |
| `POSTGRES_DB` | Postgres | railway | Default database name |
| `DATABASE_URL` | Postgres | - | Private connection string for other services |
| `POSTGRES_USER` | Postgres | (secret) | Postgres superuser name |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated Postgres password |

## Configuration

- **Start command:** `/bin/sh -c "cd /dist/backend && pnpm exec prisma migrate deploy && exec tini -s -- node /usr/src/app/aio_run.mjs"`
- **Healthcheck:** `/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-hoppscotch-bruno-alternative)
