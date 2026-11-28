# Deploy Moli v1.1 Headless Browser for AI Agents (CDP) on Railway

Token-protected Rust headless browser for AI agents: CDP and WebDriver.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/moli-v11-headless-browser-for-ai-agents-)

## About

Moli is an open-source headless browser for AI agents, written in Rust by Lexmount. One endpoint speaks CDP, WebDriver Classic and WebDriver BiDi, so Playwright, Puppeteer, Selenium and browser-use connect to it like a remote Chrome. This template runs Moli 1.1.22 always on, behind a token.

Moli has no login of its own, and its automation server only accepts local connections. An exposed browser is a free proxy for anyone who finds it. This community template keeps Moli on loopback and puts a small gate on the Railway domain. The gate requires a token generated at deploy on every request and WebSocket. It rewrites CDP discovery so clients get your public `wss://` address. It also caps open sessions, closes idle ones and restarts Moli if it exits. Pages cannot reach your Railway private network by default. One service, no database, no volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Moli | [baranberkay96/moli-railway](https://github.com/baranberkay96/moli-railway) (branch: main) (root: /services/moli) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port of the token gate (healthcheck and public domain target). Moli itself listens on 127.0.0.1:9222 only. |
| `MOLI_MODE` | layout | layout: real layout, screenshots and coordinate clicks on demand (default). dom: DOM only, cheapest. full: layout plus images, fonts and media. |
| `MOLI_TOKEN` | (secret) | Access token, generated at deploy. Send it as ?token=, Authorization: Bearer or Basic auth password. 16+ chars of A-Z a-z 0-9 . _ ~ - |
| `BROWSER_TOKEN` | (secret) | Alias of MOLI_TOKEN under the name Railway's Browserless templates use. |
| `MOLI_LOG_LEVEL` | warn | Moli log level: debug, info, warn, error or fatal. The gate always logs sessions at info. |
| `MOLI_EXTRA_ARGS` | - | Optional extra flags for moli serve, quoted like a shell, e.g. --user-agent "MyAgent/1.0" or --http-proxy socks5://host:1080. --host and --port are reserved. |
| `MOLI_IDLE_TIMEOUT` | 1800 | Close a WebSocket session after this many seconds without traffic in either direction. 0 = never. |
| `MOLI_MAX_SESSIONS` | 10 | Maximum open WebSocket sessions (CDP or BiDi connections); more get HTTP 429. 0 = unlimited. |
| `BROWSER_WS_ENDPOINT` | - | Public CDP WebSocket URL for Playwright connectOverCDP, Puppeteer browserWSEndpoint or browser-use. Reference as ${{Moli.BROWSER_WS_ENDPOINT}}. |
| `MOLI_SESSION_TIMEOUT` | 0 | Maximum lifetime of a WebSocket session in seconds, idle or not. 0 = unlimited. |
| `BROWSER_WEBDRIVER_ENDPOINT` | - | Public WebDriver (Selenium) URL. Authenticate with Basic auth (any user, password MOLI_TOKEN) or a Bearer header; browserName moli. |
| `BROWSER_WS_ENDPOINT_PRIVATE` | - | CDP WebSocket URL over Railway's private network (no egress). Reference as ${{Moli.BROWSER_WS_ENDPOINT_PRIVATE}} from services in this project. |
| `MOLI_BLOCK_PRIVATE_NETWORKS` | true | Block pages from reaching private, loopback and link-local addresses (Railway private network, metadata IP). Set false only to browse your own private services. |
| `BROWSER_WEBDRIVER_ENDPOINT_PRIVATE` | - | WebDriver URL over Railway's private network, same authentication as the public one. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation · **Tags:** moli, headless-browser, cdp, playwright, puppeteer · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/moli-v11-headless-browser-for-ai-agents-)
