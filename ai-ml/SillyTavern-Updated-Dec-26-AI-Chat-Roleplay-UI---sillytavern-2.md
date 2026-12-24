# Deploy SillyTavern [Updated Dec '26] (AI Chat & Roleplay UI) on Railway

SillyTavern AI chat & roleplay UI: official image, password, saved chats

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sillytavern-2)

## About

SillyTavern is a popular open-source chat and roleplay interface for AI models: character cards, group chats, lorebooks (World Info), extensions, and connections to OpenAI, Claude, Gemini, OpenRouter, KoboldCpp, Ollama and many more.

This template runs the **official** SillyTavern image (`ghcr.io/sillytavern/sillytavern:1.20.1`) **pinned by digest**, not a third-party copy or `:latest`. It is **password-protected from the first second**: basic auth is on, with a random password generated at deploy (`ST_PASSWORD` in Variables, user `admin`). Your characters, chats, settings and API keys live on a persistent volume, so they survive redeploys. No inputs needed.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SillyTavern | `ghcr.io/sillytavern/sillytavern:1.20.1@sha256:80f7e48a34c6f7189cef14181ab1064ab790ab7b76c0d4d18da3077a24acda57` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ST_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'if [ -z "${ST_PASSWORD:-}" ]; then echo "ST_PASSWORD is empty. Set it on the SillyTavern service (Variables) and redeploy." >&2; exit 1; fi; export SILLYTAVERN_PORT="${PORT:-8000}" SILLYTAVERN_LISTEN=true SILLYTAVERN_WHITELISTMODE=false SILLYTAVERN_BASICAUTHMODE=true SILLYTAVERN_BASICAUTHUSER_USERNAME="${ST_USERNAME:-admin}" SILLYTAVERN_BASICAUTHUSER_PASSWORD="$ST_PASSWORD" SILLYTAVERN_ENABLEUSERACCOUNTS=false SILLYTAVERN_PERUSERBASICAUTH=false SILLYTAVERN_BROWSERLAUNCH_ENABLED=false SILLYTAVERN_SECURITYOVERRIDE=false SILLYTAVERN_HOSTWHITELIST_SCAN=false SILLYTAVERN_FORWARDEDHEADERS_TRUSTEDPROXIES="[\"::1\",\"127.0.0.1\",\"100.64.0.0/10\"]" TZ="${TZ:-UTC}"; cd /home/node/app && exec tini -- ./docker-entrypoint.sh'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/sillytavern-2)
