# Deploy Byname on Railway

Track brand mentions and citations in AI answers with Byname and Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/byname)

## About

[Byname](https://byname.dev/) is an open-source AI visibility tracker from Unkey. Ask the questions your buyers ask, then see which brands appear in the answers, where they rank, and which pages get cited.

The application is stateless. Keep PostgreSQL and the encryption key when upgrading the app image. A separate cron service is unnecessary because the built-in scheduler handles recurring checks.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Byname | `ghcr.io/unkeyed/byname:0.8.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Byname | 8080 | Internal HTTP port. Keep this aligned with the Railway HTTP proxy. |
| `PUBLIC_URL` | Byname | - | HTTPS origin for passkeys and setup. Update this when switching to a custom domain. |
| `SETUP_TOKEN` | Byname | (secret) | Open PUBLIC_URL/setup/<SETUP_TOKEN> once to register the first admin passkey. Keep this token private. |
| `DATABASE_URL` | Byname | - | Private connection to the included PostgreSQL database. Byname runs migrations on startup. |
| `ENCRYPTION_KEY` | Byname | - | Back up this key with your database. Byname needs it to decrypt provider credentials and two-factor secrets. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/byname)
