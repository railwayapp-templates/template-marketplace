# Deploy Waline on Railway

Self-hosted Waline comments for blogs, SQLite, zero-field deploy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/waline-1)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/waline-1?utm_campaign=waline)

![Waline logo (upstream project logo)](https://raw.githubusercontent.com/INAPP-Mobile/waline/main/assets/waline-banner.png)

Waline is a simple, safe comment system for blogs and static sites (3.1k+ GitHub stars) — an open-source Disqus alternative with markdown comments, likes, pageview counters, emoji reactions, social login, and a moderation dashboard. Visitors can comment with just a nickname and email. One click deploys it as a single service with SQLite persistence and a generated login-token secret.

This template wraps the official upstream image (`lizheming/waline` v1.44.1), pinned by digest. The stock image listens on a fixed port and expects you to download an empty SQLite database into the data directory by hand; this wrapper honors Railway's injected `$PORT`, seeds the database onto the volume on first boot, and generates the `JWT_TOKEN` secret for you — no Postgres companion and no manual setup steps.

What gets deployed:

- **Waline** — single Node.js service, image pinned by digest, volume at `/data` (SQLite database with comments, users, and pageview counters)
- **Zero-field deploy form** — `JWT_TOKEN` is a generated secret; nothing to type
- **Admin account** — the first account registered at `/ui` becomes the administrator; register it immediately after deploying
- **Live example widget** — the root URL serves a working comment widget, so you can verify the deployment before embedding it

After deploying, register the admin account at `/ui`, then paste the Waline client snippet into your blog with `serverURL` set to your Railway domain. Optionally set `SECURE_DOMAINS` to your blog's domain plus this service's domain to lock embedding down.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| waline | [INAPP-Mobile/waline](https://github.com/INAPP-Mobile/waline) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JWT_TOKEN` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Blogs · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/waline-1)
