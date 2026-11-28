# Deploy Feishin on Railway

Modern web music player for Navidrome, Jellyfin and Subsonic

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-feishin-navidrome-web-player)

## About

This template deploys Feishin, a web music player for a server you already run, as independent community packaging of jeffvli/feishin v1.17.0 (GPL-3.0). It is not affiliated with or endorsed by Feishin, Navidrome, or Jellyfin.

This template runs the unmodified upstream Feishin 1.17.0 web image, which is GPL-3.0 licensed and maintained independently by the community.

Railway handles the hosting side: it builds the container, provides a public HTTPS domain, runs a health check on the root path, and restarts the service if it stops.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| feishin | `ghcr.io/onepush-dev/feishin:1.17.0` | Web service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-feishin-navidrome-web-player)
