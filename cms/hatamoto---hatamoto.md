# Deploy hatamoto on Railway

Open-source CMS in one Go binary: site, admin and API on Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hatamoto)

## About

Hatamoto is an open-source CMS. One Go binary serves the website, the admin and the API, and PostgreSQL stores all content. You get a fast server-rendered site, a block editor, a media library, SEO fields, redirects, sitemaps, sandboxed WebAssembly plugins and themes, built-in backups and signed automatic updates.

Hosting Hatamoto takes two pieces: the hatamoto container and a PostgreSQL 16 database. On first boot the container runs every database migration, generates its own server secret and prints a one-time setup link and code in the deploy logs. You open that link, enter the code and create the admin account. Uploads, secrets, backups and update releases live on a single volume mounted at /data, so they survive redeploys. A built-in supervisor installs signed updates in place and rolls back an update that fails its health check, so the service stays up without manual image bumps.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| hatamoto | `ghcr.io/zen-labs-corp/hatamoto:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | hatamoto | 8080 | Address hatamoto binds to. Leave at 0.0.0.0. |
| `API_HOST` | hatamoto | 0.0.0.0 | Port hatamoto listens on. Must equal PORT; leave as is. |
| `API_PORT` | hatamoto | - | Optional. Sender address for emails, e.g. hello@your-domain. |
| `SMTP_FROM` | hatamoto | - | Optional. SMTP server for password resets and invites, e.g. smtp.resend.com. |
| `SMTP_HOST` | hatamoto | - | Optional. SMTP port, usually 587. |
| `SMTP_PORT` | hatamoto | 587 | production turns on JSON logs, HSTS and secure cookies. Leave as is. |
| `ENVIRONMENT` | hatamoto | production | PostgreSQL connection URL. Prefilled from the Postgres service; leave as is. |
| `DATABASE_URL` | hatamoto | - | Optional. SMTP password or API key. |
| `SMTP_PASSWORD` | hatamoto | (secret) | Optional. SMTP username. |
| `SMTP_USERNAME` | hatamoto | (secret) | Optional. Sender name shown in emails, e.g. your site name. |
| `SMTP_FROM_NAME` | hatamoto | - | Public address of your site. Change to https://your-domain after adding a custom domain. |
| `PUBLIC_BASE_URL` | hatamoto | - | Runs the container as root so it can write to the Railway volume. Leave at 0. |
| `MEDIA_UPLOAD_DIR` | hatamoto | /data/uploads | Railway proxy range allowed to pass the visitor IP. Leave as is. |
| `HATAMOTO_TRUSTED_PROXIES` | hatamoto | 10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,100.64.0.0/10,fc00::/7 | Railway proxy range allowed to pass the visitor IP |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** CMS · **Verified:** Yes

[View on Railway →](https://railway.com/deploy/hatamoto)
