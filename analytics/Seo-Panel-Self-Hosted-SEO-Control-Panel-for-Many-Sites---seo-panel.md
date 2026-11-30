# Deploy Seo Panel | Self-Hosted SEO Control Panel for Many Sites on Railway

Seo Panel 6: rank tracking, site audits, backlinks and SEO reports

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/seo-panel)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/seo-panel?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=seo-panel)

[Seo Panel](https://www.seopanel.org/) is an open-source SEO control panel for managing many websites from one place: keyword rank tracking, a site auditor, backlink and indexed-page checks, page speed, Search Console and Google Analytics reports, sitemap generation, and scheduled reports per site and per client. It has user accounts and plans, so agencies can give each client their own login. This template runs the current release on PHP 8.3 with MariaDB, installed for you, with no setup page left open.

The stack is two services: Seo Panel and a private MariaDB.

- **Installed from the first second.** The database is created on first boot with a generated password for the `spadmin` login. Seo Panel's web installer, and the config file it would rewrite, are blocked: the default `spadmin`/`spadmin` never exists.
- **Reports run on schedule.** The rank, backlink, saturation, page speed and analytics checks, and the site auditor, run every 15 minutes inside the service, the way Seo Panel's cron setup page asks for. No separate cron service.
- **Upgrades on redeploy.** When the image brings a new Seo Panel release, the next start applies its database upgrade before serving.
- **Current PHP.** The official image is PHP 8.1.0, which no longer gets security fixes; this one is PHP 8.3.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb:11.8.10` | Database |
| Seo Panel | [two-workspaces/seopanel](https://github.com/two-workspaces/seopanel) (root: /) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MARIADB_DATABASE` | MariaDB | seopanel | Database created on first start |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Auto-generated root password |
| `PORT` | Seo Panel | 8080 | Port Apache listens on - leave as is |
| `DB_HOST` | Seo Panel | - | MariaDB host - private network only, leave as is |
| `DB_NAME` | Seo Panel | - | Database name - leave as is |
| `DB_PASSWORD` | Seo Panel | (secret) | MariaDB password - wired to the bundled MariaDB, leave as is |
| `SEOPANEL_URL` | Seo Panel | - | Site address. On a custom domain, set it to https://your.domain |
| `SEOPANEL_ADMIN_EMAIL` | Seo Panel | admin@example.com | Admin email, set on first boot only |
| `SEOPANEL_ADMIN_PASSWORD` | Seo Panel | (secret) | Password for the 'spadmin' login, set on first boot only - change it in Seo Panel afterwards |

## Configuration

- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --sql-mode=NO_ENGINE_SUBSTITUTION`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics · **Languages:** Shell, Dockerfile, PHP

[View on Railway →](https://railway.com/deploy/seo-panel)
