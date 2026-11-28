# Deploy OmniRoute v3.8 Self-Hosted AI Gateway on Railway

One OpenAI-compatible endpoint for your own AI keys, with fallback.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/omniroute-v38-self-hosted-ai-gateway)

## About

OmniRoute is an open-source AI gateway: one OpenAI-compatible endpoint in front of the AI providers you already use, with routing, automatic fallback, usage tracking and a web dashboard. This template runs OmniRoute 3.8.53 on Railway with a generated dashboard password, a generated API key and a persistent volume.

OmniRoute stores your provider keys and OAuth tokens, so a public instance must be locked down. This community template pins the official OmniRoute 3.8.53 image by digest and starts it behind a small wrapper. The dashboard needs a password generated at deploy, and every `/v1` request needs an API key. Provider credentials are encrypted in SQLite on a Railway volume, so they survive redeploys. The wrapper checks every variable: a wrong value falls back to a safe default instead of failing the deploy, and an unusable password locks the login instead of leaving it open. Keyless third-party endpoints are blocked by default.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OmniRoute | [baranberkay96/omniroute-railway](https://github.com/baranberkay96/omniroute-railway) (branch: main) (root: /services/omniroute) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 20128 | Port for the dashboard and the /v1 API. Keep 20128: the public domain and healthcheck use it. |
| `MACHINE_ID_SALT` | - | Per-deployment salt for OmniRoute's machine id (upstream default is a public string). |
| `OMNIROUTE_API_KEY` | (secret) | Gateway API key for /v1, generated at deploy. Send it as Authorization: Bearer. You can add more keys in the dashboard. |
| `AUTH_COOKIE_SECURE` | true | Send the dashboard session cookie over HTTPS only. Railway domains are HTTPS. |
| `OMNIROUTE_ENDPOINT` | - | OpenAI-compatible base URL for your apps and coding tools. Reference as ${{OmniRoute.OMNIROUTE_ENDPOINT}}. |
| `OMNIROUTE_PASSWORD` | (secret) | Dashboard password, generated at deploy (8-200 characters). Change it here and redeploy to reset the dashboard password. |
| `OMNIROUTE_MEMORY_MB` | - | Node heap limit in MB. Empty: half of the service's memory limit, at most 1024. Raise for large fan-out combos. |
| `NEXT_PUBLIC_BASE_URL` | - | Public URL for OAuth callbacks and dashboard links. Update it if you add a custom domain. |
| `LIVE_WS_ALLOWED_ORIGINS` | - | Origins allowed to open the dashboard's live WebSocket. Add your custom domain, comma-separated. |
| `OMNIROUTE_PUBLIC_BASE_URL` | - | Public origin OmniRoute checks browser requests against. Keep it equal to NEXT_PUBLIC_BASE_URL. |
| `OMNIROUTE_ENDPOINT_PRIVATE` | - | Base URL over Railway's private network for services in this project (no egress). |
| `OMNIROUTE_BLOCK_KEYLESS_PROVIDERS` | true | true: block providers that need no account of yours (anonymous free endpoints). Routes only use accounts and keys you connect. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML · **Tags:** omniroute, ai-gateway, llm-gateway, llm-router, openai-compatible · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/omniroute-v38-self-hosted-ai-gateway)
