# Deploy Paseo Hub on Railway

Self-hosted Paseo Hub that starts coding agents on your own machines

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paseo-hub)

## About

Paseo Hub is the optional, self-hostable service that sits above your Paseo daemons. It receives events from GitHub, Slack, Discord, Linear, schedules and inbound webhooks, and starts coding agents on the daemons you enroll. The daemons, and the agents they run, stay on your own machines; Hub only routes work to them.

This template deploys two services: Hub from the official `ghcr.io/getpaseo/hub` image, and a Railway Postgres database connected over the private network. Hub runs its database migrations at startup and serves its dashboard on the Railway domain over HTTPS.

Hub must stay running. Slack Socket Mode, the Discord gateway and scheduled triggers all depend on one always-on instance, so keep sleeping off and run a single replica.

The first owner account is created at startup from `PASEO_BOOTSTRAP_OWNER_EMAIL` and a generated `PASEO_BOOTSTRAP_OWNER_PASSWORD`, so the dashboard is never left open for whoever reaches it first. New sign-ups are invite-only by default.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Hub | `ghcr.io/getpaseo/hub:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Hub | 3000 | Port Hub listens on. Railway routes the public domain to it. |
| `NODE_ENV` | Hub | production | Runs Hub in production mode, with structured JSON logs. |
| `DATABASE_URL` | Hub | - | Connection string for the Postgres service, over the private network. |
| `PASEO_HUB_APP_URL` | Hub | - | Hub's public HTTPS origin. Change it if you add a custom domain. |
| `PASEO_HUB_AUTH_SECRET` | Hub | (secret) | Signs dashboard sessions. Changing it signs everyone out. |
| `PASEO_BOOTSTRAP_OWNER_EMAIL` | Hub | - | Email for the first owner account. You sign in with it. |
| `PASEO_BOOTSTRAP_ORGANIZATION` | Hub | Paseo | Name of the first organization, created at first start. |
| `PASEO_BOOTSTRAP_OWNER_PASSWORD` | Hub | (secret) | Temporary password for the first sign-in. Hub makes you change it; then delete this variable. |
| `PASEO_HUB_TRUSTED_CLIENT_IP_HEADER` | Hub | x-real-ip | Header Railway's edge sets to the client's IP address. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Start command:** `node dist/index.js`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/paseo-hub)
