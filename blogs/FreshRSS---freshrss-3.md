# Deploy FreshRSS on Railway

FreshRSS — self-hosted RSS reader with auto-refresh and mobile API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/freshrss-3)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/freshrss-3?utm_campaign=freshrss)

![FreshRSS reading interface](https://raw.githubusercontent.com/INAPP-Mobile/freshrss/main/assets/freshrss-screenshot.png)

FreshRSS is a free, self-hosted RSS and Atom feed aggregator. Follow blogs, news, podcasts and newsletters in one private reader — with categories, tags, full-text search, WebSub push, and a Google Reader / Fever API for mobile clients. This template installs itself on first boot and seeds your admin account, so there is no setup wizard and no default password to dig out of logs.

What gets deployed:

- **One service** — the official FreshRSS v1.31.0 image (Apache + PHP), pinned by digest, listening on Railway's injected port.
- **One volume** — SQLite databases, configuration and user data at `/data`.
- **Automatic refresh** — feeds actualize twice an hour via the built-in cron.
- **Seeded admin** — sign in as `admin` with the generated password; the same value works as the mobile API password.

FreshRSS runs as a single always-on service. Apache serves the web UI and API; a cron job inside the same container refreshes every feed at minutes 7 and 37, so articles are current whenever you open the reader or a mobile client syncs. All state — subscriptions, articles, read/starred flags, configuration — lives in SQLite databases on the persistent volume, which keeps the deployment cheap: no separate database service to run.

The wrapper derives Apache's listen port and FreshRSS's `base_url` from the live Railway environment on every boot, installs FreshRSS silently on first boot, and keeps registration closed with anonymous reading off. You add users from the admin panel when you want them.

| Setting | Value |
| --- | --- |
| Runtime | Official `freshrss/freshrss` v1.31.0 image (Debian, Apache, PHP), digest-pinned |
| Plan | Smallest Railway plan is enough; scale memory for thousands of feeds |
| Port | Railway's injected `PORT`, derived at boot |
| Persistence | Volume at `/data` (config + SQLite + user data) |
| Healthcheck | `/i/` login page, unauthenticated 200 |

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| freshrss | [INAPP-Mobile/freshrss](https://github.com/INAPP-Mobile/freshrss) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/i/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Blogs · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/freshrss-3)
