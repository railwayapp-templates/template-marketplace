# Deploy Nginx Proxy Manager on Railway

Web UI for Nginx reverse proxy hosts, redirects and SSL certificates.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vXq1Wp)

## About

Nginx Proxy Manager is an open-source web interface for managing Nginx reverse proxies, redirects and access lists. You configure proxy hosts in a browser-based admin panel instead of writing Nginx config by hand.

This template deploys the official `jc21/nginx-proxy-manager` image as a single service, with a persistent volume at `/data` for its database, Nginx config and certificates. Railway's public domain points at the admin UI on port 81.

The first admin account is created from `INITIAL_ADMIN_EMAIL` and a generated `INITIAL_ADMIN_PASSWORD`, so the admin UI is never left open for whoever reaches it first. Sign in with that email and the password from the service's Variables tab.

Railway allows one volume per service, while the image expects both `/data` and `/etc/letsencrypt`. The template's start command keeps certificates on the same volume at `/data/letsencrypt`. It also removes a stray development config that ships in current images and stops Nginx from starting ([upstream issue #6063](https://github.com/NginxProxyManager/nginx-proxy-manager/issues/6063)).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nginx-proxy-manager | `jc21/nginx-proxy-manager:2` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 81 | Port |
| `INITIAL_ADMIN_EMAIL` | - | Email for the first admin account. |
| `INITIAL_ADMIN_PASSWORD` | (secret) | Password for the first admin account. Find it in the service's Variables tab. |

## Configuration

- **Start command:** `sh -c "rm -f /etc/nginx/conf.d/dev.conf && mkdir -p /data/letsencrypt && rm -rf /etc/letsencrypt && ln -s /data/letsencrypt /etc/letsencrypt && exec /init"`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/vXq1Wp)
