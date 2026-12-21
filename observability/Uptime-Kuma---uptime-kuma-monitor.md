# Deploy Uptime Kuma on Railway

Website monitoring. Alerts and status pages for websites, APIs and servers.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/uptime-kuma-monitor)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/uptime-kuma-monitor?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=uptime-kuma-monitor)

[Uptime Kuma](https://uptime.kuma.pet/) is an open-source, self-hosted monitoring tool. It checks your websites, APIs, TCP ports, DNS records, databases and more every few seconds, alerts you through 90+ notification services (Telegram, Discord, Slack, webhooks, email and others) when something goes down, and publishes public status pages for your users. This template runs Uptime Kuma 2.5.12 on SQLite with the data on a Railway volume and creates your admin account on first boot.

The stack is one service with one volume.

- **Upstream's image, pinned.** Uptime Kuma runs the official `louislam/uptime-kuma:2.5.12-slim` image (SQLite, no bundled Chromium or MariaDB), not `latest`. The wrapper ([source](https://github.com/two-workspaces/uptime-kuma)) only adds a first-boot step.
- **No open setup pages.** A fresh Uptime Kuma asks the first visitor to pick a database and create the admin. This template picks SQLite and creates the admin from `KUMA_ADMIN_USERNAME` and the generated `KUMA_ADMIN_PASSWORD` before the URL goes live.
- **Ready for Railway's proxy.** First boot turns on "trust proxy", so logins and logs show your visitors' real IPs, and sets the primary base URL to your Railway domain, so links in notifications point to your dashboard.
- **Data on the volume.** Monitors, heartbeat history, status pages and settings live in `/app/data` and survive redeploys and upgrades.
- **Small footprint.** Uptime Kuma idles at about 150 MB of RAM with a few monitors, so it fits the Free plan for small setups.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Uptime Kuma | [two-workspaces/uptime-kuma](https://github.com/two-workspaces/uptime-kuma) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3001 | Port Railway routes to - leave as is |
| `KUMA_BASE_URL` | - | Primary base URL used in notification links, set on first boot - change it later in Settings, General |
| `KUMA_ADMIN_PASSWORD` | (secret) | Admin password, used on first boot only - change it later in Settings, Security |
| `KUMA_ADMIN_USERNAME` | (secret) | Admin username, created on first boot |
| `UPTIME_KUMA_DB_TYPE` | sqlite | Store data in SQLite on the volume (skips the database setup page) |

## Configuration

- **Healthcheck:** `/api/entry-page`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Observability · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/uptime-kuma-monitor)
