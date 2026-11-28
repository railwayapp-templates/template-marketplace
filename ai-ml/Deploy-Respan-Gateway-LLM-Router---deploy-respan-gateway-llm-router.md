# Deploy Deploy Respan Gateway LLM Router on Railway

Rust LLM gateway: OpenAI, Anthropic and Gemini APIs to any model

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-respan-gateway-llm-router)

## About

This template deploys the open-source Respan Gateway as a single Rust service on Railway, with a generated client key and a public domain. It is an independent Railway packaging template, not an official or endorsed listing, and it is not affiliated with the Respan Gateway authors. Railway builds nothing here: it deploys the prebuilt ghcr.io/onepush-dev/respan-gateway:0.3.0 image, which wraps the upstream release binary.

This template runs one stateless Respan Gateway service on the upstream 0.3.0 binary, with a public domain on port 8080, automatic HTTPS and a generated client key guarding the API and /ui/. The startup wrapper boots with a placeholder provider so you can reach the UI first; upstream refuses to boot without provider configuration.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| respan-gateway | `ghcr.io/onepush-dev/respan-gateway:0.3.0` | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `RESPAN_CLIENT_KEYS` | Gateway API key(s) clients send as Bearer, x-api-key or x-goog-api-key; also unlocks the web UI and admin API (generated, 48 chars; comma-separate to add more) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-respan-gateway-llm-router)
