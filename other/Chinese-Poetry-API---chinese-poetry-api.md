# Deploy Chinese Poetry API on Railway

REST and GraphQL API over a database of classical Chinese poetry

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chinese-poetry-api)

## About

[Chinese Poetry API](https://github.com/palemoky/chinese-poetry-api) is a ready-to-run API server over the open chinese-poetry corpus: Tang and Song poems, authors, dynasties and search, with built-in IP rate limiting.

This template runs the official `palemoky/chinese-poetry-api:latest` image. The poetry data ships inside the image, so there is nothing to configure. The API listens on Railway's `PORT` and `/api/v1/health` returns its status; `/api/v1/stats` shows corpus counts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Chinese Poetry API | `palemoky/chinese-poetry-api:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/chinese-poetry-api)
