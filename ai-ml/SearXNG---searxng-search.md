# Deploy SearXNG on Railway

Private metasearch engine with the JSON API on, for AI agents and apps

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/searxng-search)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/searxng-search?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=searxng-search)

[SearXNG](https://github.com/searxng/searxng) is a free, privacy-respecting metasearch engine. It queries Google, Bing, DuckDuckGo, Brave, Wikipedia and 70+ other engines, merges the results and never profiles you. This template runs the official image with the **JSON API switched on**, so Open WebUI, n8n, LangChain, Perplexica and your own scripts can use it as a web-search tool right away.

One service, no database and no volume. The official `searxng/searxng` image runs pinned to a dated release. A generated secret signs cookies and image-proxy URLs. The base URL follows your Railway domain. On boot, the start command adds `json` to the allowed result formats; everything else is upstream's defaults. It idles at about 100 MB, so it fits the smallest plan.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SearXNG | `ghcr.io/searxng/searxng:2026.10.28-c360868e5` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Railway routes the domain and healthcheck to. Do not change. |
| `SEARXNG_SECRET` | (secret) | Signs cookies and image-proxy URLs. Generated for you. |
| `GRANIAN_WORKERS` | 1 | Web worker processes. 1 keeps it near 150 MB; raise it on bigger plans for more concurrent searches. |
| `SEARXNG_LIMITER` | false | Bot limiter. Off, so AI apps and scripts can call the JSON API. Turning it on also needs a Valkey service and SEARXNG_VALKEY_URL. |
| `SEARXNG_BASE_URL` | - | Public URL of this instance, used in links, OpenSearch and the JSON API. Change it if you add a custom domain. |
| `SEARXNG_PUBLIC_INSTANCE` | false | Marks the instance as public (stricter bot checks, needs the limiter). Keep false for a private instance. |

## Configuration

- **Start command:** `/bin/sh -c "sed -i '1i search: {formats: [html, json]}' /usr/local/searxng/settings.template.yml; exec /usr/local/searxng/entrypoint.sh"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/searxng-search)
