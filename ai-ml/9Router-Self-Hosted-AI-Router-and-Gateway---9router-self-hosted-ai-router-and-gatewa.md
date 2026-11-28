# Deploy 9Router Self-Hosted AI Router and Gateway on Railway

OpenAI-compatible gateway for your own AI provider keys, with fallback.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/9router-self-hosted-ai-router-and-gatewa)

## About

9Router is an open-source AI router and gateway. It gives your coding tools and apps one OpenAI-compatible endpoint (plus Anthropic- and Gemini-style routes) and forwards each request to the provider accounts and API keys you connect, with format translation, model fallback and usage tracking. This template runs 9Router 0.5.116 with a password-protected dashboard and a ready-made API key.

9Router is a Next.js dashboard and routing engine in one Node.js process that stores its state in SQLite. This community template runs the upstream image pinned by digest on a Railway volume, so every deploy runs the same bytes and your providers, keys and settings survive redeploys. Security is on from the first boot: the dashboard password and an API key are generated at deploy, the `/v1` API rejects every request without a valid key, and a boot self-check logs that it does. Invalid values in the deploy form never fail the deploy; they fall back safely and the log says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| 9Router | [baranberkay96/9router-railway](https://github.com/baranberkay96/9router-railway) (branch: main) (root: /services/9router) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 20128 | Port 9Router listens on (dual-stack); healthcheck and public domain target. |
| `BASE_URL` | - | Public URL of this instance (used for OIDC/SAML sign-in callbacks). |
| `JWT_SECRET` | (secret) | Signs dashboard session cookies. Changing it signs everyone out. |
| `API_KEY_SECRET` | (secret) | Secret 9Router uses for the checksum part of keys created in the dashboard. |
| `MACHINE_ID_SALT` | - | Salt for 9Router's instance id. Keep it stable after the first deploy. |
| `INITIAL_PASSWORD` | (secret) | Dashboard login password, generated at deploy (12-128 chars). Used until you set a password in the dashboard. |
| `NINEROUTER_API_KEY` | (secret) | API key for /v1, generated at deploy and added to 9Router at boot. Empty removes it. 32-200 chars of A-Z a-z 0-9 . _ ~ - |
| `NINEROUTER_PUBLIC_BASE_URL` | - | OpenAI-compatible base URL for clients outside Railway. Reference only; not read by 9Router. |
| `NINEROUTER_PRIVATE_BASE_URL` | - | Base URL for services in this project over the private network (no egress). Reference only. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML · **Tags:** 9router, ai-gateway, llm-router, openai-compatible, claude-code · **Languages:** JavaScript, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/9router-self-hosted-ai-router-and-gatewa)
