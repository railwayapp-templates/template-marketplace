# Deploy Strapi on Railway

Strapi 5 headless CMS on Postgres, admin ready on first boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/strapi-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/strapi-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=strapi-server)

[Strapi](https://github.com/strapi/strapi) is the leading open-source headless CMS. You model content types in the admin panel, editors fill them in, and Strapi serves them through a REST API (GraphQL with a plugin) to any website, app or static-site build. This template runs Strapi 5 in production mode on Postgres, with Media Library uploads on a volume and the super admin created on first boot.

Two services: Strapi (the admin panel and the API) and Postgres (content, users, settings). Uploads from the Media Library go to a volume at `/data`, so images and files survive redeploys.

A fresh Strapi shows a "create the first administrator" form at `/admin` to whoever opens it first. This template creates that account on first boot from `STRAPI_ADMIN_EMAIL` and `STRAPI_ADMIN_PASSWORD` instead, so the form is never offered. Every secret (`APP_KEYS`, the JWT secrets, token salts and the encryption key) is generated per deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Strapi | [two-workspaces/strapi](https://github.com/two-workspaces/strapi) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `HOST` | Strapi | :: | Listen on IPv4 and IPv6 so the private network reaches Strapi - leave as is |
| `PORT` | Strapi | 1337 | Port Strapi listens on - leave as is |
| `APP_KEYS` | Strapi | - | Session keys - auto-generated, keep them secret |
| `JWT_SECRET` | Strapi | (secret) | Signs end-user (Users & Permissions) logins - auto-generated, keep it secret |
| `PUBLIC_URL` | Strapi | - | Strapi's public URL - set it to your custom domain when you add one |
| `DATABASE_URL` | Strapi | - | Postgres - private network, leave as is |
| `API_TOKEN_SALT` | Strapi | (secret) | Salt for API tokens - auto-generated, changing it invalidates every API token |
| `ENCRYPTION_KEY` | Strapi | - | Encrypts stored secrets - auto-generated, never change it |
| `DATABASE_CLIENT` | Strapi | postgres | Database type - leave as is |
| `ADMIN_JWT_SECRET` | Strapi | (secret) | Signs admin sessions - auto-generated, keep it secret |
| `STRAPI_ADMIN_EMAIL` | Strapi | - | Super admin login, created on first boot. Set your own email before deploying, or change it in Strapi afterwards |
| `TRANSFER_TOKEN_SALT` | Strapi | (secret) | Salt for data-transfer tokens - auto-generated |
| `STRAPI_ADMIN_PASSWORD` | Strapi | (secret) | Super admin password, set on first boot only - copy it from here to log in, then change it in Strapi |
| `STRAPI_TELEMETRY_DISABLED` | Strapi | true | No usage data sent to Strapi - set to false to allow it |
| `POSTGRES_DB` | Postgres | strapi | Database name |
| `DATABASE_URL` | Postgres | - | Connection URL for Strapi - private network, leave as is |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |

## Configuration

- **Healthcheck:** `/admin`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** CMS · **Languages:** TypeScript, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/strapi-server)
