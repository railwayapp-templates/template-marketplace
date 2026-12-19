# Deploy Instatic CMS - Postgres on Railway

Design, build and manage powerful static sites from state-of-the-art CMS

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/instatic-cms-postgres)

## About

Instatic is an open-source, self-hosted CMS with a built-in visual editor, real-time co-editing, and a first-class plugin system. Pages publish as plain, semantic HTML and hand-clean CSS, with no framework runtime shipped to your visitors.

Read more: https://instatic.com

This template runs the official Instatic Docker image as a Bun service connected to a Railway-managed Postgres database over Railway's private network. Postgres stores all content, users, and settings. A Railway volume mounted at `/app/storage` on the app service holds uploaded media, fonts, plugin packages, and published pages, so they survive redeploys. Railway provides the public HTTPS domain, health checks, and the generated encryption key. Open the URL after the first deploy and create your owner account.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| corebunch/instatic:latest | `ghcr.io/corebunch/instatic:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | corebunch/instatic:latest | 8080 | Port the Instatic server listens on inside the container. Leave at 8080. |
| `STATIC_DIR` | corebunch/instatic:latest | /app/dist | Path to the built admin app inside the image. Leave as /app/dist. |
| `UPLOADS_DIR` | corebunch/instatic:latest | /app/storage/uploads | Where media, fonts, plugins and published pages are stored. Must be on the /app/storage volume. The database doesn’t hold these files, so back up this volume as well as Postgres. |
| `DATABASE_URL` | corebunch/instatic:latest | - | Connection to the Railway Postgres service over the private network. Set by the template; leave as is. |
| `PUBLIC_ORIGIN` | corebunch/instatic:latest | - | Public URL of the site, used for the login and CSRF origin check. If you add a custom domain, add it here separated by a comma. |
| `INSTATIC_SECRET_KEY` | corebunch/instatic:latest | (secret) | Encryption key for stored AI credentials, plugin secrets and 2FA seeds. Back it up: if it’s lost or changed, those must be set up again. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** CMS · **Verified:** Yes

[View on Railway →](https://railway.com/deploy/instatic-cms-postgres)
