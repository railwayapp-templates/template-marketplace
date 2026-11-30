# Deploy Open Web Analytics | Self-Hosted Google Analytics Alternative on Railway

Open Web Analytics 1.14: GA-style reports, heatmaps and session replays

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-web-analytics)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/open-web-analytics?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=open-web-analytics)

[Open Web Analytics](https://www.openwebanalytics.com/) (OWA) is open-source web analytics in the Google Analytics mould: visitors, sessions, pageviews, traffic sources, search terms, campaigns, entry and exit pages, countries, browsers, ecommerce transactions and goals, plus click heatmaps and "domstream" session replays. It has users and per-site permissions, and a WordPress plugin. This template runs the current release on PHP 8.3 with MariaDB, installed for you, with the web installer locked away.

Two services: Open Web Analytics (Apache + PHP) and a private MariaDB with its own volume.

- **Installed from the first second.** The database and the `admin` account are created on first boot, with the password from `OWA_ADMIN_PASSWORD`. The web installer is blocked, so a fresh deployment can't be claimed by a stranger.
- **Only the public endpoints are public.** Everything except the dashboard, the tracker script and the logging endpoint is denied.
- **Real visitor addresses.** The visitor's IP comes from the header Railway's edge sets; `X-Forwarded-For` sent by a browser is ignored, so visitors can't fake their country.
- **Upgrades apply themselves.** Each start runs OWA's schema updates, and OWA's scheduler (report rollups, partition rotation) ticks every minute inside the service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb:11.8.10` | Database |
| Open Web Analytics | [two-workspaces/open-web-analytics](https://github.com/two-workspaces/open-web-analytics) (root: /) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MARIADB_DATABASE` | MariaDB | owa | Database created on first start |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Auto-generated root password |
| `PORT` | Open Web Analytics | 8080 | Port Apache listens on - leave as is |
| `DB_HOST` | Open Web Analytics | - | MariaDB host - private network only, leave as is |
| `DB_NAME` | Open Web Analytics | - | Database name - leave as is |
| `OWA_URL` | Open Web Analytics | - | OWA's address. On a custom domain, set it to https://your.domain |
| `OWA_SECRET` | Open Web Analytics | (secret) | Seed for OWA's keys and salts - leave as is |
| `DB_PASSWORD` | Open Web Analytics | (secret) | MariaDB password - wired to the bundled MariaDB, leave as is |
| `OWA_SITE_URL` | Open Web Analytics | https://example.com | First website to track, created on first boot - add more in OWA |
| `OWA_ADMIN_EMAIL` | Open Web Analytics | admin@example.com | Admin email, set on first boot only |
| `OWA_ADMIN_PASSWORD` | Open Web Analytics | (secret) | Password for the 'admin' login, set on first boot only - change it in OWA afterwards |

## Configuration

- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --sql-mode=NO_ENGINE_SUBSTITUTION`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/open-web-analytics)
