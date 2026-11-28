# Deploy shiori-railway-template on Railway

Self-hosted bookmarks with offline page archives (single binary + SQLite)

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/shiori-railway-template)

## About

Deploying provisions one service (Shiori v1.8.0, official image pinned by digest) with one 5 GB volume mounted at `/data` holding the SQLite database, offline page archives, thumbnails, and ebooks. Deploys are healthcheck-gated on `GET /system/liveness` (unauthenticated, dotless) and restart on failure. There are no required variables and no deploy-form prompts; sessions survive restarts because the wrapper generates and persists a session-signing secret on first boot. On Railway's shared vCPU the service idles around 50–80 MB of RAM — the smallest footprint in this template family.

Shiori keeps everything in `/data`: `shiori.db` (SQLite with WAL), `archive/` (one file per archived page), `thumb/`, and `ebook/`. The embedded database means there is no second service, no database credentials, and nothing to configure — the entire template is the app plus its volume. Search, tagging, and the readable archive viewer all work out of the box, and the REST API is compatible with the official Firefox and Chrome browser extensions. Backups are as simple as copying the `/data` tree. Optional post-deploy variables from upstream's documented list (`SHIORI_DATABASE_URL` for MySQL/Postgres, `SHIORI_HTTP_ACCESS_LOG`, `SHIORI_HTTP_ROOT_PATH`) can be added later without touching the template.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| shiori | [lNamelessl/shiori-railway-template](https://github.com/lNamelessl/shiori-railway-template) | Web service |

## Configuration

- **Healthcheck:** `/system/liveness`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/shiori-railway-template)
