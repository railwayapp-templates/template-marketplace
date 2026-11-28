# Deploy Hatamoto CMS on Railway

Go CMS with signed WASM plugins, MCP server and AI-crawler stats

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-hatamoto-cms)

## About

This template deploys Hatamoto CMS, an open-source Go content management system, as a web app plus a private Postgres 16 database, with a visual page builder, signed plugins and built-in AI-crawler analytics.

This template runs the unmodified Hatamoto v1.2.1 image, independent community packaging not endorsed by Zen Labs, with a start script that prepares the data volume and waits for Postgres.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hatamoto-db | `ghcr.io/onepush-dev/hatamoto-db:16` | Database |
| hatamoto | `ghcr.io/onepush-dev/hatamoto:v1.2.1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_PASSWORD` | hatamoto-db | (secret) | Generated password for the hatamoto Postgres user; referenced by the app's DATABASE_URL. |
| `DATABASE_URL` | hatamoto | - | Postgres connection string to the private hatamoto-db service (built from its generated password). |
| `PUBLIC_BASE_URL` | hatamoto | - | Public HTTPS URL of the site, used for canonical links, sitemaps and emails. |
| `HATAMOTO_ADMIN_PATH` | hatamoto | - | Secret admin address (one path segment, generated per deploy); open the public domain plus this path, then /setup, on first run. |
| `HATAMOTO_SETUP_CODE` | hatamoto | - | One-time setup code (generated) required by the first-run wizard to create the owner account. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/deploy-hatamoto-cms)
