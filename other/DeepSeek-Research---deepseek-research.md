# Deploy DeepSeek Research on Railway

Deep research reports from one prompt - cited, saved, shareable

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deepseek-research)

## About

You are hosting a single FastAPI service (uvicorn on python:3.12-slim, pinned dependencies, running as a non-root user) that serves a small server-rendered UI, consumes one streaming DeepSeek Chat Completions call per report (deepseek_web_search tool + thinking enabled + safety_check high), and stores reports in SQLite on the /data volume. The only required configuration is the `DEEPSEEK_API_KEY` variable (your key from platform.deepseek.com — billed to your account at $0.75 per 1,000 searches plus token usage; reports cost roughly $0.02–0.25 each at list rates and take a few minutes). `APP_ACCESS_PASSWORD` arrives pre-generated as a per-deploy secret; `MAX_REPORTS` and `MAX_OUTPUT_TOKENS` are optional knobs. Generation is deliberately one-at-a-time (in-process lock, single worker) so a burst of topics cannot pile up silent spend; the container idles at well under 100 MB RAM.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| deepseek-research | [lNamelessl/deepseek-research-railway-template](https://github.com/lNamelessl/deepseek-research-railway-template) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `DEEPSEEK_API_KEY` | (secret) |
| `APP_ACCESS_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Python, HTML, CSS, JavaScript, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/deepseek-research)
