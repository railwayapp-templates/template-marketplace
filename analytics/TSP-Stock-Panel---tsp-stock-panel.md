# Deploy TSP Stock Panel on Railway

Self-hosted A-share quant workbench: strategies, backtests, monitoring

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tsp-stock-panel)

## About

[TSP](https://github.com/shy3130/tick-stock-panel) is a self-hosted workbench for China A-share quantitative research: custom strategies, backtests, factor research, market monitoring and an AI assistant, with data stored locally as Parquet files.

This template runs the official `ghcr.io/shy3130/tick-stock-panel:latest` image (FastAPI backend plus the web UI in one container) with a persistent volume at `/app/data`. The access password is generated for you: open the service Variables tab, copy `AUTH_PASSWORD`, then sign in at the public URL. Market data comes from third-party sources; enter your own data and LLM API keys in the app settings afterwards.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| TSP Stock Panel | `ghcr.io/shy3130/tick-stock-panel:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `AUTH_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/tsp-stock-panel)
