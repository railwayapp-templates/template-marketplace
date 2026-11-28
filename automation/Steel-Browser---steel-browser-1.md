# Deploy Steel Browser on Railway

Steel Browser — API-key-locked browser API for AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/steel-browser-1)

## About

Steel Browser is the open-source browser API for AI agents and apps: a batteries-included headless Chromium behind a REST API, with sessions, scraping, screenshots, PDFs, and a raw Chrome DevTools Protocol WebSocket that Puppeteer and Playwright connect to directly. One-click deploy creates a single Steel service with a persistent volume for browser logs — and, unlike the official template, it is **API-key locked on every route**: the generated `STEEL_API_KEY` is required as an `Authorization: Bearer`, `x-api-key`, or `?apiKey=` credential, or once in a browser at `/login` to unlock the built-in UI. After deploy, open the public URL, log in with the key, and the live session viewer at `/ui` works immediately.

Hosting Steel Browser on Railway keeps your browser automation on your own infrastructure instead of a SaaS. The deployment is a single always-on service: an nginx gateway on Railway's injected port requires the generated API key on every route except `GET /v1/health` (the platform probe), serves the `/login` page that stores the key as a cookie so the UI, Swagger docs, and DevTools debugger all work in the browser, and proxies `/devtools/` to the internal CDP debugger. The wrapper derives the public domain and TLS setting at boot, so the `websocketUrl` Steel hands back is a reachable `wss://` URL, and pins the image by manifest digest so a redeploy never silently pulls a new upstream build. The deploy form has one generated field and nothing to type.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| steel-browser | [INAPP-Mobile/steel-browser](https://github.com/INAPP-Mobile/steel-browser) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `STEEL_API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation · **Languages:** Dockerfile, Shell, HTML

[View on Railway →](https://railway.com/deploy/steel-browser-1)
