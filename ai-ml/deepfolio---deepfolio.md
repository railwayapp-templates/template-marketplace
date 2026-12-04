# Deploy deepfolio on Railway

Open-source AI deep research workbench

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deepfolio)

## About

**DeepFolio** *(formerly Deep Research Web UI)* is an open-source AI deep research workbench. Ask a question, steer the autonomous multi-round investigation as evidence comes in, and receive a cited report with generative UI charts, tables, and verbatim source excerpts that you can inspect, revise across versions (`v1 → v2`), and export to Markdown or PDF.

Hosting DeepFolio requires only a single stateless container running `anotia/deepfolio:latest` on port `3000` with no external database or persistent volume—research threads are stored locally in each visitor's browser (IndexedDB). Out of the box, the service starts in **Client Mode** (`NUXT_PUBLIC_SERVER_MODE=false`), allowing visitors to supply their own API keys in the browser with zero server-side setup. For shared or team deployments, enable **Server Mode** (`NUXT_PUBLIC_SERVER_MODE=true`) via Railway environment variables to keep provider keys on the server with built-in SSRF protection, concurrency limits, optional outbound proxy support, and password gating (`NUXT_ACCESS_PASSWORD`).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| anotia/deepfolio | `anotia/deepfolio:latest` | Web service |

## Configuration

- **Healthcheck:** `/api/access`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deepfolio)
