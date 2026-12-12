# Deploy Browserless 2.65 (Chromium) on Railway

Headless Chrome API for Puppeteer and Playwright, token-protected

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/browserless-263-chromium)

## About

Browserless is headless Chrome as a service. Connect Puppeteer or Playwright to a remote browser over a websocket, or call its REST API to get rendered HTML, screenshots, PDFs and scraped data. This template runs Browserless v2 from the official image, pinned to release v2.65.0, behind a generated token.

Browserless is a single stateless service: it launches a fresh Chromium for each session and deletes the temporary profile afterwards, so no database or volume is needed. This template uses the official `ghcr.io/browserless/chromium:v2.65.0` image directly, with no wrapper or extra proxy. Every session, API, management and metrics route requires the generated `TOKEN` (as `?token=` or a Bearer header). The server listens on IPv4 and IPv6, so other services reach it over Railway's private network on port 3000. Session limits are sized for Railway: 5 concurrent sessions, a queue of 10 and a 5-minute session timeout, all adjustable. A healthcheck and restart-on-failure are set.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Browserless | `ghcr.io/browserless/chromium:v2.65.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOST` | :: | Listen on all IPv4 and IPv6 addresses (Railway private network is IPv6) |
| `PORT` | 3000 | Port Browserless listens on |
| `DEBUG` | browserless*,-**:verbose,-**:trace,-**:debug | Log namespaces (debug module syntax). Default keeps info, warnings and errors. Adding debug lines logs each session's launch options, including TOKEN |
| `TOKEN` | (secret) | API token (generated). Every browser session and API call needs it, as ?token=TOKEN or Authorization: Bearer TOKEN |
| `QUEUED` | 10 | Requests that wait for a free session before new ones get HTTP 429 |
| `TIMEOUT` | 300000 | Maximum session length in milliseconds (300000 = 5 minutes). Sessions are closed after it, so a stuck script cannot hold memory forever |
| `PROXY_URL` | - | Public URL Browserless reports in /json/version and session links |
| `CONCURRENT` | 5 | Browser sessions that run at the same time. A Chromium session typically takes a few hundred MB RAM; 5 fits a small plan, raise it with your memory limit |
| `DEBUG_COLORS` | false | Plain log lines without terminal colour codes |
| `BROWSER_TOKEN` | (secret) | Alias of TOKEN for other services: ${{Browserless.BROWSER_TOKEN}} |
| `BROWSER_DOMAIN` | - | Public domain, for building your own URLs |
| `BROWSER_WS_ENDPOINT` | - | Public Puppeteer / CDP websocket URL with the token |
| `BROWSER_PORT_PRIVATE` | - | Private-network port (the service port; older templates used 3001 through a proxy) |
| `BROWSER_HTTP_ENDPOINT` | - | Public base URL of the REST API (/chromium/content, /chromium/screenshot, /chromium/pdf ...) |
| `BROWSER_DOMAIN_PRIVATE` | - | Private-network domain, for building your own URLs |
| `BROWSER_PLAYWRIGHT_ENDPOINT` | - | Public Playwright websocket URL with the token (chromium.connect) |
| `BROWSER_WS_ENDPOINT_PRIVATE` | - | Puppeteer / CDP websocket URL over the private network, for services in this project |
| `BROWSER_HTTP_ENDPOINT_PRIVATE` | - | REST API base URL over the private network |
| `BROWSER_PLAYWRIGHT_ENDPOINT_PRIVATE` | - | Playwright websocket URL over the private network |

## Configuration

- **Start command:** `bash -c 'if [ "$PROXY_URL" = "https://" ]; then unset PROXY_URL; fi; exec ./scripts/start.sh'`
- **Healthcheck:** `/favicon-32x32.png`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation

[View on Railway →](https://railway.com/deploy/browserless-263-chromium)
