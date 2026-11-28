# Deploy Presenton Presentations on Railway

Presenton AI presentation generator with login and PPTX/PDF export

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/presenton-presentations)

## About

Presenton is an open-source AI presentation generator. Give it a topic, notes or a document, and it writes the outline and the slides with the language model you connect, then exports the deck as PowerPoint (PPTX) or PDF. This template runs the official Presenton image, pinned by digest, with a generated admin login and a volume that keeps your decks, exports and settings.

The template deploys one Presenton service with a 5,000 MB volume at `/app_data`. Sign in as `admin` with the generated `AUTH_PASSWORD` from the service's Variables tab. Presenton creates that account on the first boot, before it serves any request, and its first-run setup stays closed. Keep `AUTH_USERNAME` and `AUTH_PASSWORD` set: the service refuses to start without a password of 16 or more characters, and refuses `DISABLE_AUTH`. Presenton's login protects the UI, the API, your presentations, uploads and exports, and the MCP endpoint; by upstream design, uploaded fonts and template assets are served without a login.

Bring your own model key: after signing in, open Settings and connect OpenAI, Anthropic, Google, Azure OpenAI, Bedrock, OpenRouter, an Ollama server or any OpenAI-compatible endpoint. Calls are billed to your provider account. The database, uploads, images, exports and settings live on the volume, so they survive restarts and redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Presenton | `ghcr.io/presenton/presenton:v0.9.12-beta@sha256:dd444e4384df0caeb7cb96a26bfa7543a12d2be19c83d661446b2087d09aed54` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 80 | Port of the image's nginx, which serves the UI, the API and /mcp. Railway routes the domain and health check here. |
| `AUTH_PASSWORD` | (secret) | Generated password of that administrator. Keep it set (16 to 128 characters) or the service refuses to start; changing it later does not change the login. |
| `AUTH_USERNAME` | (secret) | Username of the administrator Presenton creates on the first boot: 3 to 128 of A-Z a-z 0-9 . _ @ -. Keep it set. |
| `DISABLE_ANONYMOUS_TRACKING` | true | true keeps Presenton's anonymous browser analytics (Mixpanel) off. With any other value, Presenton's Privacy setting decides. |

## Configuration

- **Start command:** `/bin/sh -ec 'n=$(printf %s "${AUTH_PASSWORD:-}" | LC_ALL=C.UTF-8 wc -m) || n=0; if ! [ "$n" -ge 16 ] || ! [ "$n" -le 128 ]; then echo "Presenton refused to start: AUTH_PASSWORD must stay set to 16 to 128 characters" >&2; exit 64; fi; case "${AUTH_USERNAME:-}" in ""|*[!A-Za-z0-9._@-]*) u=0 ;; *) u=$(printf %s "$AUTH_USERNAME" | LC_ALL=C wc -c) || u=0 ;; esac; if ! [ "$u" -ge 3 ] || ! [ "$u" -le 128 ]; then echo "Presenton refused to start: AUTH_USERNAME must stay set to 3 to 128 of the characters A-Z a-z 0-9 . _ @ -" >&2; exit 64; fi; if [ -n "${DISABLE_AUTH:-}" ]; then echo "Presenton refused to start: DISABLE_AUTH must be unset, it turns off every login" >&2; exit 64; fi; if [ -z "${PRESENTON_PUBLIC_URL:-}" ] && [ -n "${RAILWAY_PUBLIC_DOMAIN:-}" ]; then export PRESENTON_PUBLIC_URL="https://${RAILWAY_PUBLIC_DOMAIN}"; fi; exec node /app/start.js'`
- **Healthcheck:** `/api/v1/auth/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app_data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/presenton-presentations)
