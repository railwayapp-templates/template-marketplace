# Deploy FastAPI Metered API on Railway

FastAPI app with API keys, rate limits and per-customer usage counts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fastapi-metered-api)

## About

FastAPI Metered API is a small FastAPI app where every request needs an API key. The UsageRail Python SDK runs inside the app and checks the key, applies each customer's rate limit and quota, and counts usage per customer and per route. There is no gateway in front of it.

The template deploys one service: uvicorn serving the app on the port in `PORT`. It needs one variable, `USAGERAIL_APP_KEY`, which you get by creating an app in the UsageRail console (steps at https://usagerail.com/docs/quickstart). Without it the app exits at startup with a message saying so. The SDK syncs keys and limits every 15 seconds and sends usage counts every 60 seconds. It also tries a final report when uvicorn shuts down gracefully, as on a redeploy; a forced stop can lose counts it hadn't sent. Customers, keys and plans are managed in the console, not in this repo.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| railway-fastapi-starter | [usagerail/railway-fastapi-starter](https://github.com/usagerail/railway-fastapi-starter) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port uvicorn listens on; the public domain points here. |
| `USAGERAIL_APP_KEY` | - | App key from the UsageRail console (starts with urk_test_ or urk_live_). Steps: https://usagerail.com/docs/quickstart |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** Python

[View on Railway →](https://railway.com/deploy/fastapi-metered-api)
