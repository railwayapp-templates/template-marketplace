# Deploy Skillbox on Railway

Self-hosted, versioned skills library and MCP server for AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-skillbox)

## About

This template deploys Skillbox, a self-hosted, versioned skills library and MCP server for AI agents, as two Railway services: the app and Postgres 16.15.

Skillbox is an open-source, self-hosted skills library and MCP server for AI agents, released under the MIT license by kitze.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| skillbox-db | `ghcr.io/onepush-dev/skillbox-db:16.15` | Database |
| skillbox | `ghcr.io/onepush-dev/skillbox:dfc974f` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_PASSWORD` | skillbox-db | (secret) | Password for the skillbox Postgres user, generated per deploy and referenced by DATABASE_URL. |
| `DATABASE_URL` | skillbox | - | Postgres connection string, built from the skillbox-db service's password and private domain. Leave as is. |
| `SKILLBOX_ORIGIN` | skillbox | - | Public HTTPS origin of the app, set to your Railway domain. Update it if you add a custom domain. |
| `SKILLBOX_ADMIN_TOKEN` | skillbox | (secret) | Owner sign-in key, generated per deploy (48 chars). Paste it on the login page. It also encrypts stored integration secrets, so keep it and do not change it after setup. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-skillbox)
