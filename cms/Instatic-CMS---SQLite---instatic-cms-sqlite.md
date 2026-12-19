# Deploy Instatic CMS - SQLite on Railway

Design, build and manage powerful static sites from state-of-the-art CMS

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/instatic-cms-sqlite)

## About

Instatic is an open-source, self-hosted CMS with a built-in visual editor, real-time co-editing, and a first-class plugin system. Pages publish as plain, semantic HTML and hand-clean CSS, with no framework runtime shipped to your visitors.

Read more: https://instatic.com

This template runs the official Instatic Docker image as a single Bun service backed by SQLite, so there is no separate database to provision or pay for. A Railway volume mounted at `/app/storage` holds the database, uploaded media, fonts, plugin packages, and published pages, so everything survives redeploys. Railway provides the public HTTPS domain, health checks, and the generated encryption key. Open the URL after the first deploy and create your owner account.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| corebunch/instatic:latest | `ghcr.io/corebunch/instatic:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the Instatic server listens on inside the container. Leave at 8080. |
| `STATIC_DIR` | /app/dist | Path to the built admin app inside the image. Leave as /app/dist. |
| `UPLOADS_DIR` | /app/storage/uploads | Where media, fonts, plugins and published pages are stored. Must be on the /app/storage volume. |
| `DATABASE_URL` | sqlite:/app/storage/data/cms.db | Database connection. Defaults to SQLite on the volume. Use a postgres:// URL to switch to Postgres. |
| `PUBLIC_ORIGIN` | - | Public URL of the site, used for the login and CSRF origin check. If you add a custom domain, add it here separated by a comma. |
| `INSTATIC_SECRET_KEY` | (secret) | Encryption key for stored AI credentials, plugin secrets and 2FA seeds. Back it up: if it’s lost or changed, those must be set up again. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`

**Category:** CMS · **Verified:** Yes

[View on Railway →](https://railway.com/deploy/instatic-cms-sqlite)
