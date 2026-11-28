# Deploy Crucix on Railway

Open-data intelligence dashboard with 27 live sources

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/crucix-1)

## About

[Crucix](https://github.com/calesthio/Crucix) is a self-hosted intelligence dashboard that pulls satellite, flight, radiation, economic, market and conflict data from 27 open sources and renders it on one page.

This template runs the published `ghcr.io/calesthio/crucix:latest` image with a persistent volume at `/app/runs` for sweep history. It works without any API keys; add keys such as `FRED_API_KEY`, `FIRMS_MAP_KEY` or an LLM key in the service variables to enable more sources and alerts. The dashboard is public and read-only.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Crucix | `ghcr.io/calesthio/crucix:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/runs`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/crucix-1)
