# Deploy SerpBear on Railway

Self-hosted search engine rank tracker with keyword alerts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/serpbear-1)

## About

[SerpBear](https://github.com/towfiqi/serpbear) is an open-source search engine position tracking app: it checks where your domains rank for your keywords and emails you about changes.

This template runs the official `towfiqi/serpbear` image with a persistent volume at `/app/data` for the SQLite database. Sign in with the username `admin` and the generated `PASSWORD` variable (see the service Variables tab). To scrape rankings, add a scraper service key (ScrapingAnt, ScrapingRobot, SerpApi and others) under Settings after signing in. `SECRET` and `APIKEY` are generated for you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SerpBear | `towfiqi/serpbear` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SECRET` | (secret) |
| `PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/serpbear-1)
