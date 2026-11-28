# Deploy WriteFreely on Railway

Self-hosted minimalist blogging platform with federation

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/writefreely-1)

## About

WriteFreely is a clean, Markdown-based publishing platform made for writers: start a blog, share knowledge, or build a community — with federation, so people on the fediverse can follow your blog. One click deploys the official image (writefreely/writefreely v0.17.3, AGPL-3.0) as a single service with an embedded SQLite database. The deploy form has one generated field — an admin password — and nothing else to fill in. On first boot the admin account (`owner` + your generated password) is created automatically; log in and write your first post.

WriteFreely runs as one Go-binary service from the official image, pinned by digest. The config, SQLite database, and federation keys live on a Railway volume (`/data`) and survive redeploys. The binary boots in about a second and runs in well under 256 MB, so it fits easily on the Hobby plan with no companion services. Railway's injected `PORT` is written into the generated `config.ini` on every boot, and the healthcheck is the landing page (`/`, unauthenticated).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| writefreely | [INAPP-Mobile/writefreely](https://github.com/INAPP-Mobile/writefreely) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `WRITEFREELY_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Blogs · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/writefreely-1)
