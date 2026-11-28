# Deploy Komga on Railway

Self-hosted comic, manga & ebook server with web reader

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/komga-2)

## About

Komga is a free, open-source media server for comics, manga, BDs, magazines and eBooks — a responsive web reader with reading-progress tracking, OPDS feeds, Kobo and KOReader sync, and multi-user libraries. With 8,000+ GitHub stars, it is the established self-hosted comic server, and it runs as a single service with an embedded SQLite database — no companion database to manage.

What gets deployed:

- **komga** — web UI + reader (Kotlin + Spring Boot); first registered user becomes the admin, sample comic seeded on first boot

The deploy form has zero fields — nothing to fill in. On first boot a 2-page sample comic is placed in `/config/libraries/sample`, so your first library has something to scan immediately.

One service from the official image (gotson/komga v1.30.1, MIT, pinned by digest). Railway's injected `PORT` is mapped onto Spring Boot's `SERVER_PORT` on every boot, and the JVM heap is capped at 512 MB. The healthcheck is `/` (unauthenticated, 200). All persistent state — the SQLite database, thumbnails, sessions, and your book files — lives on one Railway volume at `/config`, so libraries, progress and users survive redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| komga | [INAPP-Mobile/komga](https://github.com/INAPP-Mobile/komga) | Web service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Storage · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/komga-2)
