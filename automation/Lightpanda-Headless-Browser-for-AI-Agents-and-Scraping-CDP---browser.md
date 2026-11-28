# Deploy Lightpanda | Headless Browser for AI Agents and Scraping (CDP) on Railway

Lightpanda headless browser: Playwright and Puppeteer over CDP, ~30 MB

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/browser)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/browser?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=browser)

[Lightpanda](https://github.com/lightpanda-io/browser) is an open-source headless browser built for AI agents and scraping. It is written in Zig and isn't a Chromium fork: it runs JavaScript with V8 on a real DOM, but never renders pixels, so it starts instantly and uses a fraction of Chrome's memory. It speaks the Chrome DevTools Protocol (CDP), so Playwright, Puppeteer, chromedp, browser-use and Stagehand drive it like Chrome. This template runs a pinned Lightpanda release behind a token gate.

- **Token-protected from the first second.** Lightpanda has no login of its own, and an open CDP port is a free remote browser for anyone who finds it. The gate rejects every request without `LIGHTPANDA_TOKEN`, which is generated at deploy. Send the token as a bearer header or as `?token=` in the URL.
- **No access to your private network.** Lightpanda starts with `--block-private-networks`. Pages can't reach `*.railway.internal`, private IP ranges or the cloud metadata address. Tested on Railway.
- **Works with `connectOverCDP` out of the box.** Lightpanda tells clients to connect to `ws://127.0.0.1:9222`. The gate rewrites `/json/version` so clients get your public `wss://` address instead.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Lightpanda | [two-workspaces/lightpanda](https://github.com/two-workspaces/lightpanda) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port of the token gate behind the Railway domain - leave as is. |
| `LIGHTPANDA_ARGS` | - | Extra flags for lightpanda serve, e.g. --http-proxy <url>, --user-agent <ua>, --obey-robots, --cdp-max-connections 32. |
| `LIGHTPANDA_TOKEN` | (secret) | Access token. Send it as Authorization: Bearer <token> or as ?token=<token> in the URL. Without it every request gets 401. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/browser)
