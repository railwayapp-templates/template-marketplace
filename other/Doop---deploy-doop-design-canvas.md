# Deploy Doop on Railway

Multiplayer design canvas for humans and AI agents, Paper alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-doop-design-canvas)

## About

This template deploys Doop, the open-source multiplayer design canvas where people and AI agents design together, as two linked services: the Doop app and a Postgres 16 database with persistent storage.

Doop is an open-source design canvas (AGPL-3.0) where people and AI agents work on one shareable canvas.

Railway handles the infrastructure: it provisions both services, wires the database connection and generates the auth secret and Postgres password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Doop | `ghcr.io/onepush-dev/doop:0.12.0` | Web service |
| Postgres | `postgres:16` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATABASE_URL` | Doop | - | Connection string to the bundled Postgres 16 service (private network) |
| `BETTER_AUTH_URL` | Doop | - | Public HTTPS origin of Doop, used for auth callbacks and asset URLs |
| `BETTER_AUTH_SECRET` | Doop | (secret) | Secret that signs sessions and OAuth tokens (generated, 64 chars) |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for the postgres superuser (generated, 32 chars) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-doop-design-canvas)
