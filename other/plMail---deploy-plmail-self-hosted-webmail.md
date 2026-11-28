# Deploy plMail on Railway

Self-hosted Gmail-style webmail for all your IMAP accounts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-plmail-self-hosted-webmail)

## About

This independent Railway template deploys plMail, an open-source webmail client, with PostgreSQL 18 and one all-in-one app service. It is not an official or endorsed listing, and we have no affiliation with the plMail authors.

plMail is an open-source, AGPL-3.0 webmail client that you run yourself.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| plMail | `ghcr.io/onepush-dev/plmail:0.4.1` | Web service |
| Postgres | `postgres:18-alpine@sha256:10a5c69a83035ab5239f5620d708520e8b28f5aa1f2b20143e6024532edadfb5` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATABASE_URL` | plMail | - | Connection string to the bundled Postgres 18 service |
| `ADMIN_PASSWORD` | plMail | (secret) | Password of the first admin (admin@plmail.local), created on first boot (generated, 24 chars) |
| `APP_PUBLIC_URL` | plMail | - | Public HTTPS address of plMail, used for OAuth callbacks, push and live updates |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for the postgres superuser (generated, 32 chars) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/var/data`
- **Start command:** `docker-entrypoint.sh postgres -c shared_preload_libraries=pg_stat_statements -c pg_stat_statements.track=top`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-plmail-self-hosted-webmail)
