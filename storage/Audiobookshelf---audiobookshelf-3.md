# Deploy Audiobookshelf on Railway

Self-hosted audiobook and podcast server with mobile apps

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/audiobookshelf-3)

## About

[Audiobookshelf](https://github.com/advplyr/audiobookshelf) is a self-hosted audiobook and podcast server: stream your library from any browser or the mobile apps, keep progress in sync and subscribe to podcasts.

This template runs the official `ghcr.io/advplyr/audiobookshelf:latest` image with one persistent volume at `/data`. The start command keeps config in `/data/config`, metadata and covers in `/data/metadata`, and creates `/data/audiobooks` and `/data/podcasts` for your media. On first visit create the root (admin) user right away, then add a library pointing at `/data/audiobooks` or `/data/podcasts` and upload files from the web UI.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Audiobookshelf | `ghcr.io/advplyr/audiobookshelf:latest` | Web service |

## Configuration

- **Start command:** `sh -c 'mkdir -p /data/config /data/metadata /data/audiobooks /data/podcasts && cd /app && CONFIG_PATH=/data/config METADATA_PATH=/data/metadata exec node dist-server/index.js'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/audiobookshelf-3)
