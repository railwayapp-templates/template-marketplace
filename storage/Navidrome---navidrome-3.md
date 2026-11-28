# Deploy Navidrome on Railway

Self-hosted music server and streamer compatible with Subsonic apps

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/navidrome-3)

## About

[Navidrome](https://github.com/navidrome/navidrome) is a self-hosted music server: it indexes your music collection and streams it to the browser and to Subsonic-compatible mobile and desktop apps.

This template runs the official `deluan/navidrome:latest` image with a persistent volume at `/data`. The database, cache and settings live on the volume and survive redeploys. Upload music to the volume and point Navidrome at it with the `ND_MUSICFOLDER` variable (default `/music`).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Navidrome | `deluan/navidrome:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/navidrome-3)
