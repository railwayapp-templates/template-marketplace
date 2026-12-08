# Deploy 9Router on Railway

9 Router: self-hosted AI gateway, one API for 40+ providers, with fallback

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/9router-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/9router-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=9router)

[9Router](https://github.com/decolua/9router) is a self-hosted AI gateway. It gives Claude Code, Codex, Cursor, Cline, OpenClaw and any other OpenAI- or Anthropic-compatible tool one endpoint, and routes each request to the provider accounts and API keys you connect, falling back to the next one when a quota or rate limit is hit. It also tracks usage and quota, and can shorten tool output to save tokens. This template runs the official 9Router image (0.5.123) on Railway as one service with its data on a volume, a generated dashboard password, and a start script that brings the server back when it is shut down from the dashboard.

This is a community template, not made or supported by the 9Router authors.

Open your Railway domain and log in with the password in the service's `INITIAL_PASSWORD` variable (Railway generates it at deploy). Then set your own password under **Profile**.

**Connect providers:** under **Providers**, add the API keys or accounts you want 9Router to use, then build a **Combo** if you want fallback between several models.

**Point your tools at it:** create an API key under **Endpoint** in the dashboard. Your base URL is `https://your-domain/v1` (OpenAI format; Anthropic-format tools use the same address). Requests from outside without a valid key are refused, so the address alone gives nobody access to your providers.

**The password:** `INITIAL_PASSWORD` only applies until you set your own in the dashboard; after that, changing the variable does nothing. If you forget your password, add the variable `RESET_PASSWORD=true` and redeploy: the dashboard password becomes `INITIAL_PASSWORD` again. Remove `RESET_PASSWORD` afterwards. If `INITIAL_PASSWORD` is empty, a generated one is used and printed in the deploy logs.

**Shutdown and updates:** 9Router's dashboard has a Shutdown button. In a container that would end the deployment and leave the service down until you redeploy, so here the server is simply started again a few seconds later. To really stop it, remove the deployment in Railway. 9Router's own "update available" prompt is switched off, because it asks you to run a command on the machine; this template updates when you apply the update Railway offers on the service.

**Your data:** providers, combos, API keys, settings and usage history are in a SQLite database on the volume at `/app/data`, with 9Router's own backups beside it, so they survive redeploys. The generated secrets that sign sessions and API keys are kept there too.

**Custom domain:** after adding one, set `BASE_URL` to it (for example `https://router.example.com`) and redeploy.

**Provider terms:** 9Router can use subscription accounts and free tiers of other services. Whether that is allowed is between you and each provider; read their terms before connecting an account.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| 9Router | [two-workspaces/9router](https://github.com/two-workspaces/9router) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 20128 | Port 9Router listens on. Do not change. |
| `BASE_URL` | - | The address you open 9Router at. Change it only when you add a custom domain, e.g. https://router.example.com. |
| `INITIAL_PASSWORD` | (secret) | Dashboard password, generated for you. It works until you set your own under Profile in the dashboard. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/9router-server)
