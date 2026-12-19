# Deploy Cusdis on Railway

Cusdis — privacy-friendly blog comments, no Disqus tracking

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cusdis)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/cusdis?utm_campaign=cusdis)

![Cusdis landing page](https://raw.githubusercontent.com/INAPP-Mobile/cusdis/main/assets/cusdis-screenshot.png)

Cusdis is a lightweight, privacy-friendly comment system for blogs and static sites (2.7k+ GitHub stars, GPL-3.0) — an open-source Disqus alternative with a ~5kb embed widget, a moderation dashboard, and no visitor accounts or tracking cookies. One click deploys it as a single service with SQLite persistence and a generated dashboard password.

This template wraps the official upstream image (`djyde/cusdis`, `release-dokploy` build), pinned by digest. The stock image hardcodes port 3000 and needs `NEXTAUTH_URL` set by hand before login works; this wrapper honors Railway's injected `$PORT`, derives `NEXTAUTH_URL`/`HOST` from your public domain on every boot, runs the Prisma migrations against a volume-backed SQLite database, and generates the dashboard password and JWT secret for you.

What gets deployed:

- **Cusdis** — single Next.js service, image pinned by digest, volume at `/data` (SQLite database with your sites and comments)
- **Zero-field deploy form** — `PASSWORD` and `JWT_SECRET` are generated secrets; nothing to type
- **Dashboard login** — username `admin`, password is the generated `PASSWORD` value in the service Variables tab
- **Boot-derived wiring** — public URL derived from `RAILWAY_PUBLIC_DOMAIN`, so login and approval links match your domain

After deploying, open your domain, sign in to the dashboard, create a site, and paste the embed code into your blog. New comments are held for your approval by default.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cusdis | [INAPP-Mobile/cusdis](https://github.com/INAPP-Mobile/cusdis) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PASSWORD` | (secret) |
| `JWT_SECRET` | (secret) |

## Configuration

- **Healthcheck:** `/api/auth/csrf`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Blogs · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/cusdis)
