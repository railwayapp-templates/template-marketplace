# Deploy MeTube on Railway

Self-hosted video downloader for YouTube and 1000+ sites

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/metube-4)

## About

MeTube is a self-hosted web UI for yt-dlp: paste a link from YouTube or hundreds of other sites and it downloads to your server — video, audio, playlists, channels, and subscriptions, with a queue you can watch fill up in real time. One click deploys the official image (alexta69/metube 2026.11.14, AGPL-3.0) as a single service with a persistent downloads volume. The deploy form is empty: no accounts, no setup wizard, no email step — open the URL and paste your first link.

MeTube runs as one Python (aiohttp) service from the official image, pinned by digest. Downloads, queue state, history, subscriptions, and uploaded cookies live on a Railway volume (`/downloads`) and survive redeploys. The app boots in seconds and idles in well under 256 MB; downloads are the only real load, and they are the point. Railway's injected `PORT` is honored on every boot, and the healthcheck is `/` (the UI itself, unauthenticated, 200). The stock entrypoint chowns the volume to its runtime user on boot, so Railway's root-owned volume works with no wrapper fix — the other MeTube template on the marketplace sits at 0% health with 39 deploys for exactly the port/volume handling this wrapper gets right.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| metube | [INAPP-Mobile/metube](https://github.com/INAPP-Mobile/metube) | Web service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/downloads`

**Category:** Storage · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/metube-4)
