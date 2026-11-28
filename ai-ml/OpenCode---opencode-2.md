# Deploy OpenCode on Railway

Open-source AI coding agent in your browser, password-protected.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opencode-2)

## About

OpenCode is an open-source AI coding agent. It reads and edits code, runs commands and works across whole repositories, using models from Anthropic, OpenAI, OpenRouter and many other providers. This template runs OpenCode's web interface, so you can use it from any browser.

This template runs the official OpenCode image (`ghcr.io/anomalyco/opencode`) with its web interface, protected by a password generated at deploy time. Log in with the username `opencode` and the password from the `OPENCODE_SERVER_PASSWORD` variable. On startup it installs git, SSH, bash and curl so the agent can clone and work on repositories. A volume at `/data` keeps your sessions, settings, provider logins and the `/data/workspace` folder across restarts and redeploys. Add an AI provider key as a variable when deploying, or connect providers from the web interface afterwards.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenCode | `ghcr.io/anomalyco/opencode:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the OpenCode web server listens on |
| `XDG_DATA_HOME` | /data/share | Keeps sessions and provider logins on the volume |
| `OPENAI_API_KEY` | (secret) | Optional: OpenAI API key. You can also connect providers from the web UI |
| `XDG_CACHE_HOME` | /data/cache | Keeps caches on the volume |
| `XDG_STATE_HOME` | /data/state | Keeps OpenCode state on the volume |
| `XDG_CONFIG_HOME` | /data/config | Keeps OpenCode configuration on the volume |
| `ANTHROPIC_API_KEY` | (secret) | Optional: Anthropic API key. You can also connect providers from the web UI |
| `OPENROUTER_API_KEY` | (secret) | Optional: OpenRouter API key. You can also connect providers from the web UI |
| `OPENCODE_SERVER_PASSWORD` | (secret) | Password for the web UI. Log in with the username opencode and this password |

## Configuration

- **Start command:** `/bin/sh -c "apk add --no-cache git openssh-client bash curl && mkdir -p /data/workspace && cd /data/workspace && exec opencode web --hostname 0.0.0.0 --port $PORT"`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/opencode-2)
