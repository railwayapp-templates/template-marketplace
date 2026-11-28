# Deploy Jellyfin on Railway

Free software media system to stream your own movies, music and photos

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/jellyfin-2)

## About

[Jellyfin](https://github.com/jellyfin/jellyfin) is a free, self-hosted media server: it organises your movies, shows, music and photos and streams them to browsers, phones and TVs.

This template runs the official `jellyfin/jellyfin:latest` image with a persistent volume at `/config`. Settings, users, metadata and the library database live on the volume and survive redeploys. Put media on the volume (for example under `/config/media`) or use remote storage, then add it as a library.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Jellyfin | `jellyfin/jellyfin:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/jellyfin-2)
