# Deploy Instatic Visual Website Builder and CMS on Railway

Open-source Webflow alternative: visual editor, CMS and clean HTML output.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/instatic-visual-website-builder-and-cms)

## About

Instatic is an open-source (MIT) visual website builder and CMS: a canvas editor, pages, collections and content entries, media, forms and plugins, published as clean HTML and CSS without a framework runtime. This community template runs Instatic 0.0.21 on Postgres with a persistent volume and an Owner account that exists before the site goes online.

Instatic is a single Bun server that serves the editor at `/admin` and the published site at `/` on the same domain. It keeps content, users, sessions and settings in a database (Postgres or SQLite) and writes media, fonts, plugin packages and the published pages to disk. Hosting it well means a durable database, a persistent volume for files, HTTPS with the right CSRF origin, an encryption key for stored secrets, and a first login nobody else can claim. This template pins the official 0.0.21 image, uses Railway Postgres on the private network, keeps files on a volume, runs as the image's unprivileged user and creates your Owner account from Railway variables before the HTTP port opens, so the public setup wizard is closed from the first request.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Instatic | [baranberkay96/instatic-railway](https://github.com/baranberkay96/instatic-railway) (branch: main) (root: /services/instatic) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB. |
| `PORT` | Instatic | 8080 | Port the Instatic server listens on. The public domain and the healthcheck use it. |
| `STATIC_DIR` | Instatic | /app/dist | Built admin app inside the image. Do not change. |
| `UPLOADS_DIR` | Instatic | /app/storage/uploads | Media, fonts, plugin packages and published pages. Must stay on the /app/storage volume. |
| `DATABASE_URL` | Instatic | - | Postgres on the private network. sqlite:/app/storage/data/cms.db switches to SQLite (then delete the Postgres service). |
| `PUBLIC_ORIGIN` | Instatic | - | Public origin(s) trusted by the CSRF check, comma-separated. Append https://{your-domain} when you add a custom domain. |
| `INSTATIC_VERSION` | Instatic | 0.0.21 | Instatic image tag, used as a build argument. Change it and redeploy to upgrade; read the changelog first. |
| `RUNTIME_CACHE_DIR` | Instatic | /app/storage/runtime-cache | npm packages installed at publish time for published pages. On the volume so they survive redeploys. |
| `INSTATIC_SITE_NAME` | Instatic | My Instatic Site | Site name set on the first boot. Rename the site later in Site settings. |
| `INSTATIC_SECRET_KEY` | Instatic | (secret) | Base64 32-byte key that encrypts AI provider keys, plugin secrets and MFA seeds. Generated once; keep it, never rotate it casually. |
| `TRUSTED_PROXY_CIDRS` | Instatic | - | Optional. Proxy CIDRs whose X-Forwarded-For is trusted for audit-log IPs and rate-limit keys. Never 0.0.0.0/0. |
| `INSTATIC_ADMIN_EMAIL` | Instatic | - | Required. Your email: the Owner account is created with it on first boot, before the site goes online. It is your sign-in name; Instatic never sends email. |
| `INSTATIC_ADMIN_PASSWORD` | Instatic | (secret) | Owner password, generated at deploy. Read on the first boot only; change it under Account after signing in. |
| `INSTATIC_DB_WAIT_SECONDS` | Instatic | 300 | How long the boot waits for Postgres before giving up (Railway then restarts the service). |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`

**Category:** CMS · **Tags:** instatic, cms, website-builder, webflow-alternative, visual-editor · **Languages:** TypeScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/instatic-visual-website-builder-and-cms)
