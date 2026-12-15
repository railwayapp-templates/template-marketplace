# Deploy Wallos on Railway

Wallos — self-hosted subscription tracker with budgets and reminders

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wallos-2)

## About

Wallos v6.1.1 is a self-hosted subscription tracker: add every recurring subscription, see what it costs per month and per year, set budgets per category, and get reminded before renewals. One-click deploy creates a single Wallos service with a persistent volume and no companion database: subscriptions, users, and settings live in SQLite on the volume. After deploy, open the public URL and register the first account — it becomes the admin. There is no setup wizard and no email step.

Hosting Wallos on Railway keeps your subscription list on your own volume instead of a SaaS. The deployment is a single always-on PHP service: the wrapper remaps nginx from its hardcoded `:80` to Railway's injected `PORT` on every boot, symlinks the database and logo directories onto the volume, and the upstream startup script creates and migrates the database. The deploy form is empty — Wallos needs no variables to deploy.

**Upgrading from v5.x:** redeploying moves you to v6.1.1 and the database migration runs automatically on boot — back up your volume first as a precaution. Note that importing a backup in v6 replaces your existing data (the UI warns before it does), so export before experimenting with imports.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| wallos | [INAPP-Mobile/wallos](https://github.com/INAPP-Mobile/wallos) | Web service |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/wallos-2)
