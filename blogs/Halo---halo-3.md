# Deploy Halo on Railway

Halo CMS — blog & website builder with themes and plugins

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/halo-3)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/halo-3?utm_campaign=halo)

![Halo console](https://raw.githubusercontent.com/INAPP-Mobile/halo/main/assets/halo-screenshot.png)

Halo is the open-source CMS and website builder (40k+ GitHub stars) for blogs, documentation sites, portfolios, and company websites — a modern Vue console, themes, plugins, and Markdown editing. One click deploys it with PostgreSQL storage and a generated admin password.

This template wraps the official upstream image (`halohub/halo` v2.27.4), pinned by digest, with a PostgreSQL 16 companion — upstream's production shape, instead of the embedded H2 file database the setup page itself warns against.

What gets deployed:

- **Halo** — the app service, image pinned by digest, volume at `/root/.halo2` for uploads, themes, plugins, and backups
- **PostgreSQL 16** — companion service with its own volume (all site content)
- **One generated form field** — the admin password (`ADMIN_PASSWORD`); database wiring is automatic
- **Seeded super admin** — on first boot the entrypoint creates the `admin` account through Halo's own setup endpoint, so the instance never sits on a public setup wizard anyone can claim
- **Boot-derived wiring** — Railway's injected `$PORT` is honored and the external URL is derived from `RAILWAY_PUBLIC_DOMAIN` on every boot, so permalinks and password-reset links match your domain

Open the public URL for your site; sign in at `/console` as `admin` with the generated password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | [INAPP-Mobile/halo](https://github.com/INAPP-Mobile/halo) (root: postgres) | Database |
| halo | [INAPP-Mobile/halo](https://github.com/INAPP-Mobile/halo) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `ADMIN_PASSWORD` | halo | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/actuator/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.halo2`

**Category:** Blogs · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/halo-3)
