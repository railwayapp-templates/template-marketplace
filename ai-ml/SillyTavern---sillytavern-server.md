# Deploy SillyTavern on Railway

Silly Tavern AI character chat, pinned release, login required from boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sillytavern-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/sillytavern-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=sillytavern-server)

[SillyTavern](https://github.com/SillyTavern/SillyTavern) is the power-user chat front end for large language models: character cards, group chats, lorebooks (world info), personas, prompt presets and a big extension ecosystem, on top of whatever API you bring: OpenAI, Claude, Gemini, OpenRouter, DeepSeek, KoboldCpp, Ollama and dozens more. This template runs a pinned SillyTavern release that is password-protected from the first boot, with your chats and characters on a volume.

One service, the official SillyTavern image, with a volume over its data directory: characters, chats, settings, presets, backgrounds and uploads all survive redeploys.

SillyTavern opened to the internet without protection is an open door to your API keys, so this template turns on SillyTavern's password login before anyone can reach it. The username is `admin` and the password is generated when you deploy. Every page and API call needs it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SillyTavern | `ghcr.io/sillytavern/sillytavern:1.19.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | Port SillyTavern listens on - leave as is |
| `SILLYTAVERN_PORT` | 8000 | Same port, read by SillyTavern - leave as is |
| `SILLYTAVERN_BASICAUTHMODE` | true | Password-protects the whole app - keep it on, the URL is public |
| `SILLYTAVERN_WHITELISTMODE` | false | IP whitelist off, the password protects the app instead - leave as is |
| `SILLYTAVERN_BASICAUTHUSER_PASSWORD` | (secret) | Login password - copy it from here to log in; change it any time and redeploy |
| `SILLYTAVERN_BASICAUTHUSER_USERNAME` | (secret) | Login username |
| `SILLYTAVERN_RATELIMITING_PREFERREALIPHEADER` | true | Rate-limit failed logins per visitor behind Railway's proxy, not for everyone at once - leave as is |

## Configuration

- **Start command:** `/bin/sh -c "touch /.dockerenv && exec tini -- ./docker-entrypoint.sh"`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/sillytavern-server)
