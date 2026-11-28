# Deploy Kept on Railway

Home inventory with photos, QR labels, AI assistant and MCP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-kept-home-inventory)

## About

This template runs Kept, an open-source home inventory, on Railway with its own PostgreSQL database and a persistent volume. It suits households who want a self-hosted inventory without setting up a server themselves.

Kept is open-source home inventory software you can run yourself, and this Railway template deploys the unchanged upstream 1.14.3 app beside a pgvector PostgreSQL 18 database.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kept | `ghcr.io/onepush-dev/kept:1.14.3` | Web service |
| Postgres | `pgvector/pgvector:0.8.6-pg18-bookworm@sha256:2ba9ca5f2e7daa0f0e7723cba1ee9167bab54efd3640516a44ac1a928dd67e7a` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `KEPT_PUBLIC_URL` | Kept | - | Public HTTPS address of Kept; used for links, cookies, CSRF checks and OAuth callbacks |
| `KEPT_SETUP_CODE` | Kept | - | One-time code for the first-run setup page that creates the admin; generated per deploy |
| `KEPT_DB_APP_PASSWORD` | Kept | (secret) | Password for kept_app, the login the app uses for inventory data |
| `KEPT_DB_AUTH_PASSWORD` | Kept | (secret) | Password for kept_auth, the login used for accounts and sessions |
| `KEPT_DB_OWNER_PASSWORD` | Kept | (secret) | Password for kept_owner, the login that runs migrations and backups |
| `KEPT_DB_SYSTEM_PASSWORD` | Kept | (secret) | Password for kept_system, the login used by background jobs |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password for Postgres, generated per deploy |

## Configuration

- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-kept-home-inventory)
