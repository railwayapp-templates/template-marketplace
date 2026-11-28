# Deploy Obscura Headless Browser for AI Agents (CDP) on Railway

Token-protected Rust headless browser with stealth mode, for Playwright.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/obscura-headless-browser-for-ai-agents-c)

## About

Obscura is an open-source headless browser for AI agents and web scraping, written in Rust. It runs real JavaScript in V8, speaks the Chrome DevTools Protocol (CDP), and works with Playwright and Puppeteer like a remote Chrome. It also renders screenshots and PDFs itself, without Chromium. This template runs Obscura 0.2.6 always on, behind a token, with optional stealth mode.

Obscura's CDP server has no user accounts, and an exposed browser is a free proxy for anyone who finds it. This community template keeps Obscura on loopback and puts a small gate on the Railway domain. The gate requires a token generated at deploy on every request and WebSocket. It accepts the token Browserless-style in the URL and rewrites CDP discovery so clients get your public `wss://` address. It also caps open sessions, closes idle ones and restarts Obscura if it exits. Pages cannot reach your Railway private network by default. One service, no database, no volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Obscura | [baranberkay96/obscura-railway](https://github.com/baranberkay96/obscura-railway) (branch: main) (root: /services/obscura) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port of the token gate (healthcheck and public domain target). Obscura itself listens on 127.0.0.1:9222 only. |
| `BROWSER_TOKEN` | (secret) | Alias of OBSCURA_TOKEN under the name Railway's Browserless templates use. |
| `OBSCURA_PROXY` | - | Optional outbound proxy for all page traffic, e.g. http://user:pass@host:8080 or socks5://host:1080. |
| `OBSCURA_TOKEN` | (secret) | Access token, generated at deploy. Send it as ?token=, Authorization: Bearer or Basic auth password. 16+ chars of A-Z a-z 0-9 . _ ~ - |
| `OBSCURA_STEALTH` | false | true: browser-matching TLS fingerprint, consistent browser profile and a tracker blocklist (about 3,500 domains). Off by default, as upstream. Does not solve CAPTCHAs. |
| `OBSCURA_WORKERS` | 1 | Obscura worker processes (1-32). More than 1 spreads connections over processes and restarts a crashed one without stopping the others. |
| `OBSCURA_LOG_LEVEL` | warn | Obscura log level: error, warn, info, debug, trace or off. The gate always logs sessions at info. |
| `OBSCURA_EXTRA_ARGS` | - | Optional extra flags for obscura serve, quoted like a shell, e.g. --user-agent "MyAgent/1.0" or --obey-robots. --host and --port are reserved. |
| `BROWSER_WS_ENDPOINT` | - | Public CDP WebSocket URL for Playwright connectOverCDP or Puppeteer browserWSEndpoint. Reference as ${{Obscura.BROWSER_WS_ENDPOINT}}. |
| `OBSCURA_IDLE_TIMEOUT` | 1800 | Close a CDP connection after this many seconds without traffic in either direction. 0 = never. |
| `OBSCURA_MAX_SESSIONS` | 10 | Maximum open CDP WebSocket connections; more get HTTP 429. 0 = unlimited. |
| `OBSCURA_SESSION_TIMEOUT` | 0 | Maximum lifetime of a CDP connection in seconds, idle or not. 0 = unlimited. |
| `BROWSER_WS_ENDPOINT_PRIVATE` | - | CDP WebSocket URL over Railway's private network (no egress). Reference as ${{Obscura.BROWSER_WS_ENDPOINT_PRIVATE}} from services in this project. |
| `OBSCURA_BLOCK_PRIVATE_NETWORKS` | true | Block pages from reaching private, loopback and link-local addresses (Railway private network, metadata IP). Set false only to browse your own private services. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation · **Tags:** obscura, headless-browser, cdp, playwright, puppeteer · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/obscura-headless-browser-for-ai-agents-c)
