# Deploy Mautic on Railway

Open-source marketing automation: email, segments, campaigns

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mautic-3)

## About

Mautic is the open-source marketing automation platform — the self-hosted alternative to HubSpot and Mailchimp. Track contacts, build segments, design emails, and run multi-step campaigns with lead scoring, all on infrastructure you control. One click deploys the official image (mautic/mautic v7.2.2, GPL-3.0) with a MySQL 8.4 companion: the admin account is seeded on first boot, Mautic's own cron jobs run in-container, and contacts, segments, and media survive redeploys. The deploy form has one generated field — an admin password — and nothing else to fill in. On first boot the admin account (`admin` / `admin@example.com` + your generated password) and the REST API (with HTTP Basic auth) is enabled automatically; log in and start with Contacts.

Mautic runs as one PHP + Apache service from the official image, pinned by digest, plus a MySQL 8.4 companion service. The config (`local.php`), logs, and uploaded media live on a Railway volume (`/data`) and the MySQL data on its own volume (`/var/lib/mysql`); both survive redeploys. Railway's injected `PORT` is mapped onto Apache on every boot, and the healthcheck is `/s/login` (unauthenticated, 200). Mautic's own cron schedule (segments and campaigns every 15 minutes) runs inside the web container from the upstream crontab, so automations fire with no separate cron service. The stock image never installs itself — this wrapper runs the `mautic:install` CLI on first boot and derives the site URL from the live public domain. The marketplace leader sits at 72% health; this template fixes the usual failure modes (pinned digest, PORT remap, volume persistence for all four upstream dirs, auto-seeded admin, in-container cron).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mysql | [INAPP-Mobile/mautic](https://github.com/INAPP-Mobile/mautic) (root: mysql) | Database |
| mautic | [INAPP-Mobile/mautic](https://github.com/INAPP-Mobile/mautic) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MYSQL_PASSWORD` | mysql | (secret) |
| `MYSQL_ROOT_PASSWORD` | mysql | (secret) |
| `MAUTIC_DB_PASSWORD` | mautic | (secret) |
| `MAUTIC_ADMIN_PASSWORD` | mautic | (secret) |

## Configuration

- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/s/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/mautic-3)
