# Deploy Rustrak on Railway

Lightweight self-hosted Sentry-compatible error tracking

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-rustrak-error-tracking)

## About

This template deploys Rustrak, a lightweight error tracker compatible with Sentry SDKs and DSNs, as independent community packaging of rustrak/rustrak v0.30.1 (AGPL-3.0). It is not affiliated with or endorsed by Rustrak or Sentry.

This template runs Rustrak as two services: rustrak, built from the community image ghcr.io/onepush-dev/rustrak:v0.30.1-postgres, and a private postgres:17-alpine database.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:17-alpine` | Database |
| rustrak | `ghcr.io/onepush-dev/rustrak:v0.30.1-postgres` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_PASSWORD` | postgres | (secret) | Generated password of the postgres superuser; shared with rustrak through DATABASE_URL |
| `PUBLIC_URL` | rustrak | - | Public HTTPS address written into every DSN and alert link; follows the Railway domain |
| `DATABASE_URL` | rustrak | - | Postgres connection string built from the postgres service's private domain and password |
| `CREATE_SUPERUSER` | rustrak | - | Creates the first admin on first boot (email:password) from RUSTRAK_ADMIN_PASSWORD; ignored once any user exists |
| `SESSION_SECRET_KEY` | rustrak | (secret) | Generated 64-character key that signs and encrypts login sessions; keep it stable (changing it logs everyone out) |
| `RUSTRAK_ADMIN_PASSWORD` | rustrak | (secret) | Generated password of the first admin (admin@example.com); read it here, then change it in the dashboard |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/deploy-rustrak-error-tracking)
