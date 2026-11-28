# Deploy Calibre-Web on Railway

Self-hosted ebook library for your Calibre books, with OPDS and Kobo sync

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/calibre-web-2)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/calibre-web-2)

![Calibre-Web library view with book covers](https://raw.githubusercontent.com/INAPP-Mobile/calibre-web/main/assets/calibre-web-screenshot.png)

Calibre-Web is a self-hosted ebook library — browse, search, read and download the ebooks in your own Calibre library from any browser or e-reader. Deploy it on Railway in one click: the library is a standard Calibre database on a persistent volume, the admin account is ready on first boot, and there is no setup wizard.

Calibre-Web runs as a single service on Railway.

- **What gets deployed:** one Calibre-Web service (Python + Flask) on the pinned LinuxServer `calibre-web` 0.6.27 image.
- **Database:** embedded SQLite — app settings in `app.db`, books in a real Calibre `metadata.db`. No companion database service needed.
- **Persistence:** one Railway volume at `/data`, so settings and the library survive redeploys (app settings in `/data/config`, books in `/data/books`).
- **First run:** log in as `admin` with the generated password from the deploy form. An empty Calibre library is already seeded — upload an EPUB and it appears in the grid.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| calibre-web | [INAPP-Mobile/calibre-web](https://github.com/INAPP-Mobile/calibre-web) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `CW_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/calibre-web-2)
