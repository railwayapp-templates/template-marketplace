# Deploy copyparty on Railway

Portable file server with uploads, resumable transfers and media browsing

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/copyparty-3)

## About

[copyparty](https://github.com/9001/copyparty) is a file server: browse, upload and download files over HTTP with resumable uploads, a media player, thumbnails and search.

This template runs the official `copyparty/ac` image with a volume at `/w`. Everyone can read the files; only the `admin` account can upload, change or delete. The admin password is the generated variable `ADMIN_PASSWORD` in the service's Variables tab. Log in at the top of the page with user `admin`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| copyparty | `copyparty/ac:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'printf "[accounts]\n  admin: %s\n[/w]\n  /w\n  accs:\n    r: *\n    rw: admin\n" "$ADMIN_PASSWORD" > /tmp/c.conf && exec python3 -m copyparty -c /tmp/c.conf'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/w`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/copyparty-3)
