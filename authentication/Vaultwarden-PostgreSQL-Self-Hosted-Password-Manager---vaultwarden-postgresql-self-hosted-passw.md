# Deploy Vaultwarden + PostgreSQL – Self-Hosted Password Manager on Railway

Vaultwarden with PostgreSQL and persistent storage on Railway.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vaultwarden-postgresql-self-hosted-passw)

## About

Vaultwarden is a lightweight, self-hosted password manager server compatible with Bitwarden clients. It allows you to securely store and synchronize passwords, passkeys, secure notes, and other sensitive information across supported devices. By hosting Vaultwarden on Railway, you can run your own password management service with PostgreSQL and persistent storage without managing your own physical server.

Hosting Vaultwarden requires an application server, a database, and persistent storage for its data and configuration. This Railway template simplifies deployment by providing a Vaultwarden service connected to a PostgreSQL database and a persistent Railway Volume.

The deployment uses the official Vaultwarden Docker image, with environment variables for application configuration, database connectivity, and public URL settings. Once deployed, you can access your instance through a Railway-generated domain or configure your own custom domain.

For security, configure HTTPS, keep your admin token private, and disable public registrations after creating your initial account. Regular backups of both PostgreSQL and the Vaultwarden data directory are strongly recommended.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Vaultwarden | [BigDaddyAman/vaultwarden-railway](https://github.com/BigDaddyAman/vaultwarden-railway) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DOMAIN` | Vaultwarden | - | Your public Vaultwarden URL. |
| `ADMIN_TOKEN` | Vaultwarden | (secret) | Optional admin panel token (Argon2 PHC hash). Leave empty to disable. |
| `DATA_FOLDER` | Vaultwarden | /data | Directory where Vaultwarden stores its data. Must match the Railway Volume mount path. |
| `ROCKET_PORT` | Vaultwarden | 8080 | Port used by Vaultwarden. |
| `DATABASE_URL` | Vaultwarden | - | PostgreSQL connection string from the Railway Postgres service. |
| `ROCKET_ADDRESS` | Vaultwarden | 0.0.0.0 | Listen on all network interfaces. Required for Railway. |
| `ROCKET_PROFILE` | Vaultwarden | release | Run Vaultwarden in production mode. |
| `SIGNUPS_ALLOWED` | Vaultwarden | true | Enable for initial account registration. Set to false after creating your account. |
| `ENABLE_WEBSOCKET` | Vaultwarden | true | Enable WebSocket support for live updates and notifications. |
| `INVITATIONS_ALLOWED` | Vaultwarden | false | Allow existing users to invite new users. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Authentication · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/vaultwarden-postgresql-self-hosted-passw)
