# Deploy Linkding on Railway

Self-hosted bookmark manager with tags, search and a REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/linkding-3)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/linkding-3?utm_campaign=linkding)

![Linkding bookmarks list](https://raw.githubusercontent.com/INAPP-Mobile/linkding/main/assets/linkding-screenshot.png)

Linkding is a self-hosted bookmark manager that is designed to be minimal, fast, and easy to set up. Deploy it on Railway in one click: the admin user is created automatically, your bookmarks live in SQLite on a persistent volume, and the REST API and browser extensions work out of the box.

Linkding runs as a single lightweight service on Railway.

- **What gets deployed:** one Linkding service (Django + uwsgi, Python 3.13) with a background task worker for fetching bookmark metadata.
- **Database:** embedded SQLite — no companion database service needed.
- **Persistence:** one Railway volume at `/etc/linkding/data` holds the database, secret key, favicons and previews, so bookmarks survive redeploys.
- **First login:** user `admin` with the generated password from the deploy form. No email step, no setup wizard.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| linkding | [INAPP-Mobile/linkding](https://github.com/INAPP-Mobile/linkding) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `LD_SUPERUSER_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/etc/linkding/data`

**Category:** Storage · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/linkding-3)
