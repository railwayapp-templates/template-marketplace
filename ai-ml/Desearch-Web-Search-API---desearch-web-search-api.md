# Deploy Desearch Web Search API on Railway

A small Node JSON API for Desearch web search.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/desearch-web-search-api)

## About

A small Node HTTP service that exposes Desearch web search through a JSON endpoint. It includes a Docker build and a health endpoint for Railway. About Desearch: AI search, X search and web search for AI agents, plus page extraction and X data tools.

Build with the repository Dockerfile. Set DESEARCH_API_KEY as a required secret service variable. PORT is optional and defaults to 3000 locally; Railway supplies it when deployed. Use /health as the health check path and generate a public domain to access /search.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| desearch-railway | [Desearch-ai/desearch-railway](https://github.com/Desearch-ai/desearch-railway) | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | - | HTTP listening port. Defaults to 3000 locally; Railway supplies it when deployed. |
| `DESEARCH_API_KEY` | (secret) | Your Desearch API key. Set this as a secret service variable. |

**Category:** AI/ML · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/desearch-web-search-api)
