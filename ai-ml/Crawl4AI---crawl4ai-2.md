# Deploy Crawl4AI on Railway

Open-source web crawler API that turns pages into LLM-ready markdown

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/crawl4ai-2)

## About

[Crawl4AI](https://github.com/unclecode/crawl4ai) is an open-source web crawler and scraper that turns web pages into clean markdown and structured data for LLMs and RAG pipelines.

This template runs the official `unclecode/crawl4ai:latest` image, which bundles a headless browser, Redis and the HTTP API on port 11235. A random `CRAWL4AI_API_TOKEN` is generated for you; the server only accepts connections when a token is set. Find it in the service's Variables tab and send it as `Authorization: Bearer `. The `/playground` page offers a UI for trying requests, and `/health` reports status. The image is large, so the first deploy can take a few minutes, and the browser needs at least 2 GB of RAM.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Crawl4AI | `unclecode/crawl4ai:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `CRAWL4AI_API_TOKEN` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/crawl4ai-2)
