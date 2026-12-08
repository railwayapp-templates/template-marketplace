# Deploy Umami Privacy-First Web Analytics on Railway

Privacy-first GA4 & Plausible alternative backed by Railway Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/umami-privacy-first-web-analytics)

## About

&gt; **Transparency Notice:** Maintained by [TCO Audit](https://tcoaudit.com/cloud-tco-calculator).

Deploy a lightweight, cookie-free, privacy-first **Umami** web analytics platform on Railway backed by PostgreSQL. Replace Google Analytics 4 (GA4) and per-event SaaS analytics tools like Plausible or Fathom with full data ownership, GDPR/CCPA compliance by default, and predictable infrastructure costs.

Hosting Umami on Railway gives product, marketing, and engineering teams a sub-2 KB tracking script, real-time traffic dashboards, funnel and retention reports, custom event tracking, and multi-site workspaces without third-party cookies or consent banners. Database connections and cryptographic session secrets are pre-wired for one-click deployment.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| umami | `ghcr.io/umami-software/umami:postgresql-latest` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `APP_SECRET` | umami | (secret) | Auto-generated 32-character secret for signing Umami session tokens. |
| `DATABASE_URL` | umami | - | Connection URL for the attached Railway PostgreSQL database. |
| `DATABASE_TYPE` | umami | postgresql | Database engine type for Umami analytics storage (postgresql). |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/umami-privacy-first-web-analytics)
