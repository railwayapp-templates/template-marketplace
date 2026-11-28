# Deploy Magpie AI Gateway on Railway

Magpie AI gateway + Web UI, one HTTPS domain and persistent storage

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/magpie-ai-gateway)

## About

Deploy Magpie on Railway to manage your AI model providers and serve them through a shared API endpoint. Configure providers, accounts and routing groups in the Web UI, then connect your AI tools and applications to the gateway.

The template runs the official `ghcr.io/yetone/magpie:latest` image directly, with persistent storage at `/config` and an automatically generated management key. Magpie's Web listener serves the management UI and model API on one HTTPS domain.

Magpie supports OpenAI, Anthropic and Gemini API formats, including streaming responses. Available models depend on the providers and accounts you configure.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| magpie | `ghcr.io/yetone/magpie:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3430 | Public Web UI and model API port. Keep 3430 to match the start command. |
| `MAGPIE_ADDR` | 0.0.0.0:3425 | Internal Magpie gateway listening address. Keep 0.0.0.0:3425. |
| `MAGPIE_WEB_KEY` | - | Automatically generated management key. After deployment, read this value in Railway Variables and open https://YOUR-DOMAIN/?k=YOUR-WEB-KEY. Keep it private. Model API clients use separate Gateway Keys. |
| `MAGPIE_WEB_URL` | - | Public HTTPS address of the management UI, derived automatically from the Railway domain. |
| `MAGPIE_PUBLIC_URL` | - | Public gateway root URL, derived from the Railway domain. OpenAI clients append /v1. |

## Configuration

- **Start command:** `/magpie web --addr 0.0.0.0:3430 --no-open --gateway`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/magpie-ai-gateway)
