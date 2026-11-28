# Deploy New API on Railway

LLM gateway that unifies many AI providers behind one OpenAI API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/new-api-1)

## About

[New API](https://github.com/QuantumNous/new-api) is an open-source LLM gateway and API management system. It puts OpenAI, Claude, Gemini and other providers behind one OpenAI-compatible endpoint, with keys, quotas and billing.

This template runs the official `calciumion/new-api:latest` image with a persistent volume at `/data` for the built-in SQLite database, so channels, tokens and users survive redeploys. A random `SESSION_SECRET` is generated for you. On first visit follow the setup page to create the admin account, then add your provider channels and create API tokens.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| New API | `calciumion/new-api:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SESSION_SECRET` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/new-api-1)
