# Deploy LLM Wiki v2 (CROW) on Railway

Self-hosted LLM-maintained Markdown wiki with cited answers

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-llm-wiki-v2)

## About

This template deploys LLM Wiki v2 (crow-hq/llm-wiki-v2, the CROW project) as one Railway service behind Caddy basic auth. It suits people who want a readable, self-hosted wiki they can keep in git.

This template runs the upstream crow-hq/llm-wiki-v2 v1.0.0 image as one Railway service, with a Caddy basic-auth proxy in front because the upstream server has no login of its own.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| llm-wiki | `ghcr.io/onepush-dev/llm-wiki-v2:1.0.0-r2` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `WIKI_PASSWORD` | (secret) | Generated basic-auth password for the web page and API (user admin); the wiki itself has no login. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-llm-wiki-v2)
