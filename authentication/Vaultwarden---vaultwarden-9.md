# Deploy Vaultwarden on Railway

Self-hosted password manager backed by PostgreSQL and persistent storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vaultwarden-9)

## About

Vaultwarden is a lightweight, open-source, self-hosted password manager server compatible with official Bitwarden clients (desktop, mobile, web vault, and browser extensions). Paired with PostgreSQL, this setup offers reliable concurrency and production-ready data persistence while keeping full ownership of your encrypted vault, attachments, and admin controls.

Hosting Vaultwarden with PostgreSQL on Railway combines the official `vaultwarden/server:latest` Docker image with a managed PostgreSQL database and a persistent volume mounted at `/data`. All user accounts, ciphers, and organization data are stored securely in PostgreSQL via Railway's private network (`${{Postgres.DATABASE_URL}}`), while file attachments, icon caches, and RSA keys persist in the `/data` volume across redeployments. The template automatically binds `DOMAIN` to your Railway public URL, enables WebSocket support for real-time syncing, configures a healthcheck on `/alive`, and generates a secure `ADMIN_TOKEN` via `${{secret()}}`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| vaultwarden | `vaultwarden/server:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | vaultwarden | 80 | port |
| `DOMAIN` | vaultwarden | - | domain |
| `ADMIN_TOKEN` | vaultwarden | (secret) | admin token |
| `DATA_FOLDER` | vaultwarden | /data | data folder |
| `ROCKET_PORT` | vaultwarden | 80 | rocket port |
| `DATABASE_URL` | vaultwarden | - | db url |
| `ROCKET_ADDRESS` | vaultwarden | 0.0.0.0 | rocket addr |
| `SIGNUPS_ALLOWED` | vaultwarden | true | signup allowed |
| `WEBSOCKET_ENABLED` | vaultwarden | true | websocket |
| `POSTGRES_DB` | Postgres | - | POSTGRES_DB |
| `DATABASE_URL` | Postgres | - | DATABASE_URL |
| `POSTGRES_USER` | Postgres | (secret) | Username used to initialize PostgreSQL. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | POSTGRES_PASSWORD |

## Configuration

- **Healthcheck:** `/alive`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Authentication

[View on Railway →](https://railway.com/deploy/vaultwarden-9)
