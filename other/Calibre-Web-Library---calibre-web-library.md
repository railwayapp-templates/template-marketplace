# Deploy Calibre-Web Library on Railway

Calibre-Web ebook server with an empty library and generated admin login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/calibre-web-library)

## About

Deploy Calibre-Web, the web app for browsing, reading and downloading your ebooks, with a ready-to-use empty Calibre library on a persistent volume and a generated admin password instead of the published default login. Upload books from your browser, read them in the built-in reader, and sync them to e-reader apps over OPDS.

[Calibre-Web](https://github.com/janeczku/calibre-web) (GPL-3.0) serves a Calibre ebook library over the web: search and browse by author, series and tag, read EPUB, PDF and comics in the browser, keep shelves and reading progress per user, and offer an OPDS catalog to reader apps. This template runs Calibre-Web 0.6.27 from the [linuxserver.io image](https://github.com/linuxserver/docker-calibre-web), pinned to an exact digest, with its settings and library on a 5 GB Railway volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Calibre-Web | `linuxserver/calibre-web:0.6.27-ls411@sha256:18b65a754ec18f119af36ad672b5f1e64543c89648febd6df6edf64f5ec4c5b8` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone for log and activity timestamps, for example Europe/Berlin. |
| `PORT` | 8083 | Calibre-Web's listener, which the public domain and health check use; must stay 8083. |
| `CALIBRE_WEB_ADMIN_PASSWORD` | (secret) | Generated password for the admin user, applied on first boot only (16+ characters). |

## Configuration

- **Start command:** `/bin/sh -ec 'printf %s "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" | base64 -d | gzip -dc >/tmp/railway-bootstrap.py; /lsiopy/bin/python3 -I /tmp/railway-bootstrap.py; rm -f /tmp/railway-bootstrap.py; unset CALIBRE_WEB_ADMIN_PASSWORD; exec /init'`
- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/calibre-web-library)
