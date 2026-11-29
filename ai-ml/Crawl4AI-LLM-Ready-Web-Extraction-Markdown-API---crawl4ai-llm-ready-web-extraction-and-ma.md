# Deploy Crawl4AI LLM-Ready Web Extraction & Markdown API on Railway

Self-hosted Crawl4AI API turning URLs into clean LLM-ready Markdown.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/crawl4ai-llm-ready-web-extraction-and-ma)

## About

> **Transparency Notice:** Maintained by [TCO Audit](https://tcoaudit.com/outbound-stack-builder). Partner links via `tcoaudit.com/go/*` may earn a referral commission at zero extra cost to you.

Deploy a self-hosted **Crawl4AI** REST API powered by headless Chromium to convert any JavaScript-rendered web page into clean, token-efficient, LLM-ready Markdown and structured JSON—cutting 36-month scraping and RAG ingestion costs dramatically compared to per-page SaaS APIs.

Hosting Crawl4AI on Railway isolates headless browser rendering, markdown pruning, and CSS/LLM extraction behind an authenticated HTTP API (`PORT=11235`) with persistent cache storage at `/app/data`.

This single-service template provisions `unclecode/crawl4ai:latest` with:
- Auto-generated 32-character bearer token (`CRAWL4AI_API_TOKEN`)
- Configurable concurrency ceiling (`MAX_CONCURRENT_TASKS=5`)
- Built-in `/health` probe for zero-downtime restarts
- Persistent `/app/data` volume for crawl artifacts and browser cache

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| unclecode/crawl4ai:latest | `unclecode/crawl4ai:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 11235 | Auto-generated 32-character bearer token for authenticating Crawl4AI API requests. |
| `CRAWL4AI_API_TOKEN` | (secret) | Maximum concurrent headless browser extraction tasks per instance. |
| `MAX_CONCURRENT_TASKS` | 5 | HTTP server port exposed by Crawl4AI REST API (default 11235). |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/crawl4ai-llm-ready-web-extraction-and-ma)
