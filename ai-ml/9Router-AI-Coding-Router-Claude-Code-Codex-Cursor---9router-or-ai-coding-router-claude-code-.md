# Deploy 9Router | AI Coding Router (Claude Code, Codex, Cursor) on Railway

Self-hosted router for Claude Code, Codex, Cursor across providers and keys

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/9router-or-ai-coding-router-claude-code-)

## About

9Router is an open-source, self-hosted router for AI coding tools. Claude Code, Codex, Cursor, Cline and other tools talk to one endpoint, and 9Router sends each request to the providers and API keys you connect, falling back to the next one when a quota or rate limit runs out. It is a self-hosted alternative to OpenRouter and LiteLLM.

This template runs the official 9Router image as one service, with its SQLite database on a Railway volume.

Out of the box, 9Router's dashboard password is `123456`. This template sets a generated password on the first boot, signs API keys with a generated secret, and the `/v1` API only answers to keys you issue. Your provider logins and keys stay on your own instance, and a stranger can't use them or claim it.

After deploying:

1. Open the 9Router service's public URL.
2. Log in with `INITIAL_PASSWORD` from the service's Variables tab.
3. Connect a provider under Providers: paste an API key or sign in to an account.
4. Create an API key under Endpoint, and point your tools at `https:///v1`.

A GitHub Action checks for new 9Router versions every day and smoke-tests each one before it reaches you. Railway then shows an update notice in your project, and you apply it when it suits you. Your volume is kept.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| 9Router | [railhost/9router-railway](https://github.com/railhost/9router-railway) (branch: main) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `BASE_URL` | - | Public URL of the router, used in dashboard links and SSO callbacks. Set it to your own domain if you add one. |
| `API_KEY_SECRET` | (secret) | Signs the API keys 9Router issues. Keep it: changing it breaks every key you have handed out. |
| `INITIAL_PASSWORD` | (secret) | Dashboard password. Used until you change it in the dashboard under Profile. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/9router-or-ai-coding-router-claude-code-)
