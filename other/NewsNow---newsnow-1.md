# Deploy NewsNow on Railway

Real-time trending news from many sources in one clean reader

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/newsnow-1)

## About

[NewsNow](https://github.com/newsnext/newsnow) is a clean reader for real-time trending news: it pulls hot lists from dozens of news sites and communities into one page of columns.

This template runs the official `ghcr.io/ourongxing/newsnow:latest` image with a volume at `/usr/app/.data` for its SQLite data. A random `JWT_SECRET` is generated. Open the URL after the deploy and start reading; no setup is needed. Optional GitHub login (to sync your column layout) needs a GitHub OAuth app: add `G_CLIENT_ID` and `G_CLIENT_SECRET` variables with callback `https:///api/oauth/github`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| NewsNow | `ghcr.io/ourongxing/newsnow:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JWT_SECRET` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/usr/app/.data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/newsnow-1)
