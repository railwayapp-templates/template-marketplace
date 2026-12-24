# Deploy SolidInvoice on Railway

Self-hosted invoicing for freelancers and small businesses

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/solidinvoice)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/solidinvoice?utm_campaign=solidinvoice)

![SolidInvoice dashboard (upstream screenshot)](https://raw.githubusercontent.com/INAPP-Mobile/solidinvoice/main/assets/dashboard.png)

SolidInvoice is self-hosted invoicing for freelancers and small businesses (MIT) — clients, quotes, invoices including recurring billing, payments, and tax/discount handling, without a per-seat SaaS subscription. One click deploys the app with a Postgres companion, a generated admin password, and nothing to type on the deploy form.

This template wraps the official upstream images, pinned by digest: `solidinvoice/solidinvoice` v3.1.4 (a single self-contained binary with FrankenPHP embedded) and PostgreSQL 16, wired over Railway private networking.

What gets deployed:

- **solidinvoice** — app + dashboard, volume at `/etc/solidinvoice` (secrets vault + configuration), public domain, healthcheck `GET /health`
- **postgres** — clients, invoices, quotes, and payments with its own volume; private networking only, no public domain
- **Zero-field deploy form** — `ADMIN_PASSWORD` is a generated 24-character secret; upstream's CLI installer runs on first boot, so there is no web wizard

After deploying, read `ADMIN_PASSWORD` from the solidinvoice service Variables tab and sign in as `admin@solidinvoice.local`. First login runs a short onboarding (company name and currency, first client, first invoice); change the email and password in the app settings afterwards. To email invoices, set `MAILER_DSN` to your SMTP provider's DSN.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | [INAPP-Mobile/solidinvoice](https://github.com/INAPP-Mobile/solidinvoice) (root: postgres) | Database |
| solidinvoice | [INAPP-Mobile/solidinvoice](https://github.com/INAPP-Mobile/solidinvoice) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `PG_PASSWORD` | solidinvoice | (secret) |
| `ADMIN_PASSWORD` | solidinvoice | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/etc/solidinvoice`

**Category:** Analytics · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/solidinvoice)
