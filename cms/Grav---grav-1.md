# Deploy Grav on Railway

Flat-file CMS with no database, themes, plugins and an admin panel

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grav-1)

## About

[Grav](https://github.com/getgrav/grav) is a fast flat-file CMS: pages are Markdown files, so no database is needed.

This template runs the `linuxserver/grav` image (Grav with the admin plugin) with a persistent volume at `/config`, so pages, plugins and config survive redeploys. Open `/admin` on first visit and create your admin account right away; whoever opens it first becomes the admin.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Grav | `linuxserver/grav:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/grav-1)
