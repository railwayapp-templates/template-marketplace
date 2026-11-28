# Deploy deepseek-search on Railway

Cited web-answer API on DeepSeek server-side search - no SERP keys

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deepseek-search)

## About

You are hosting a single small FastAPI service (uvicorn on python:3.12-slim, pinned dependencies, runs as a non-root user) that proxies one DeepSeek Chat Completions call with the `deepseek_web_search` server tool enabled. It is stateless: no database, no volume, nothing to back up — restarts and redeploys are always safe. Concurrency is bounded by DeepSeek's account limit (2,500 simultaneous requests), not by the container. The container idles at well under 100 MB RAM. The only configuration is the required `DEEPSEEK_API_KEY` variable (your key from platform.deepseek.com — billed to your account at ~$0.75 per 1,000 searches plus token usage); optional `SAFETY_CHECK_LEVEL` enables DeepSeek's server-side safety review for public-facing apps, which the DeepSeek ToS expects of public deployers.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| api | [lNamelessl/deepseek-search](https://github.com/lNamelessl/deepseek-search) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `DEEPSEEK_API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/deepseek-search)
