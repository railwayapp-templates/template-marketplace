# Deploy Steel Browser API for AI Agents (Token-Protected) on Railway

Self-hosted Steel headless browser API for AI agents, behind a token.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/steel-browser-api-for-ai-agents-token-pr)

## About

Steel Browser is an open-source browser API for AI agents and automation: it starts Chromium sessions on request and lets Puppeteer, Playwright, Selenium or the Steel SDK drive them, with a live session viewer and event logs. This template runs it on Railway behind an access token, because Steel itself has no login.

Steel Browser (Apache-2.0, by steel-dev) is a Node.js API that manages a Chromium instance, exposes REST endpoints for sessions, scraping actions, screenshots and PDFs, and proxies the Chrome DevTools Protocol over WebSocket. Upstream ships it without authentication, so anyone with the URL could drive the browser. This community template pins steel-dev's image by digest and puts an nginx token gateway in front: Steel's API and Chromium's DevTools port listen on 127.0.0.1 only, and every public request needs the generated token, except the `/health` endpoint that Railway's healthcheck uses. Session event logs are kept in DuckDB on a volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Steel Browser | [baranberkay96/steel-browser-railway](https://github.com/baranberkay96/steel-browser-railway) (branch: main) (root: /services/steel) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port of the token gateway (public domain and healthcheck). Steel itself listens on 127.0.0.1:3000 only. |
| `DOMAIN` | - | Public host name Steel puts into session URLs (websocketUrl, debugUrl). Change it when you add a custom domain. |
| `USE_SSL` | true | Session URLs use https:// and wss:// (Railway terminates TLS). |
| `PROXY_URL` | - | Optional outbound proxy you are allowed to use for all sessions, e.g. http://user:pass@host:8080. |
| `STEEL_BASE_URL` | - | Base URL for steel-sdk (baseURL) and the REST API. Reference it from other services. |
| `CHROME_HEADLESS` | true | Run Chromium headless. The live session viewer works in headless mode too. |
| `STEEL_API_TOKEN` | (secret) | Access token, generated at deploy. Send it as Authorization: Bearer, steel-api-key header, ?token= / ?apiKey=, or as the web UI password (user steel). |
| `STEEL_WS_ENDPOINT` | - | CDP WebSocket URL with the token for Puppeteer browserWSEndpoint / Playwright connectOverCDP. |
| `LOG_STORAGE_MAX_MB` | 1024 | At start, a session event log larger than this (MB) is replaced by a new one, so the volume never fills. 0 = no limit. |
| `LOG_STORAGE_ENABLED` | true | Keep session event logs in DuckDB on the /data volume (shown in the web UI). |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** steel, browser, headless, cdp, puppeteer · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/steel-browser-api-for-ai-agents-token-pr)
