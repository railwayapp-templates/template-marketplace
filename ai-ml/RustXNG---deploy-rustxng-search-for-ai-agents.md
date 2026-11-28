# Deploy RustXNG on Railway

SearXNG-compatible web search and grounding API for AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-rustxng-search-for-ai-agents)

## About

This template deploys RustXNG, a self-hosted, SSRF-hardened search and grounding engine that is SearXNG compatible.

This template runs one stateless RustXNG service built on the upstream 0.26.0 image. The response cache lives in memory, so there is no volume to back up.

Railway handles the container build, the HTTPS domain, the /healthz check, restarts, and a private network address for agents in the same project.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| RustXNG | `ghcr.io/onepush-dev/rustxng:0.26.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `SEARXNG_SECRET` | (secret) | Generated server secret that signs the image and favicon proxy URLs. Replaces the published default secret_key. Keep it private. |
| `SEARXNG_BASE_URL` | - | Public HTTPS URL of this instance (the Railway domain), used for absolute links, OpenSearch and proxied URLs. Change it if you add a custom domain. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-rustxng-search-for-ai-agents)
