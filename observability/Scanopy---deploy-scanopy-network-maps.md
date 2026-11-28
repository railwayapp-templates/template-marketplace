# Deploy Scanopy on Railway

Self-hosted network maps and inventory that update themselves

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-scanopy-network-maps)

## About

This template deploys Scanopy, a self-hosted server that keeps network maps and inventory current, backed by a bundled Postgres database.

This template runs the Scanopy Community Edition server (AGPL-3.0) on Railway as two services: the unmodified upstream server image with a small start wrapper, and a bundled Postgres database that stays private inside your project.

This is independent community packaging of scanopy/scanopy v0.20.0. It is not affiliated with or endorsed by Scanopy. The Commercial Edition is not used.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| scanopy | `ghcr.io/onepush-dev/scanopy-server:v0.20.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATABASE_URL` | Postgres | - | Private connection string for the bundled Postgres (database postgres, user postgres) used by Scanopy. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password of the postgres database user. Generated per deploy. |
| `SCANOPY_PUBLIC_URL` | scanopy | - | Public URL of your Scanopy server, used in invite links, password reset emails and daemon setup commands. Defaults to the Railway domain; change it if you add a custom domain. |
| `SCANOPY_DATABASE_URL` | scanopy | - | PostgreSQL connection string for Scanopy. Points at the bundled Postgres service; leave as is. |
| `SCANOPY_ADMIN_PASSWORD` | scanopy | (secret) | Password of the owner account (admin@scanopy.local) that is created automatically on first boot. Generated per deploy; copy it from this tab to sign in, then change it in your account settings. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/deploy-scanopy-network-maps)
