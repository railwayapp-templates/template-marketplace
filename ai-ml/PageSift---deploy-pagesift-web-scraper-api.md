# Deploy PageSift on Railway

Firecrawl-compatible web scraper and document parser for AI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-pagesift-web-scraper-api)

## About

This template deploys PageSift, an open-source web scraper API, as one Rust service on Railway with a persistent /data volume.

Your PageSift API key, scraped pages and crawl state stay in your own Railway project rather than on a shared hosted service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PageSift | `ghcr.io/onepush-dev/pagesift:1.2.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PAGESIFT_API_KEYS` | (secret) | Generated API key (comma-separate to add more); clients send it as Authorization: Bearer <key>. |
| `PAGESIFT_PUBLIC_URL` | - | Public base URL of this instance, used in links the API returns such as crawl job status URLs. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-pagesift-web-scraper-api)
