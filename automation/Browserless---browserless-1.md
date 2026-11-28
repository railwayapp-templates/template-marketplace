# Deploy Browserless on Railway

Headless Chromium over WebSocket and REST for Puppeteer and Playwright

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/browserless-1)

## About

[Browserless](https://github.com/browserless/browserless) runs headless Chromium in a container and exposes it over WebSocket and HTTP. Your Puppeteer or Playwright scripts connect to it instead of launching a local browser, and REST endpoints cover screenshots, PDFs, content scraping and more.

This template runs the official `ghcr.io/browserless/chromium` image. A random access token is generated for you as the `TOKEN` variable, and every browser session and API call needs it, so strangers cannot use your browsers. Open the service's Variables tab in Railway and copy `TOKEN`.

Connect a script with `wss://?token=` (Puppeteer `connect` or Playwright `connectOverCDP`), or call the REST APIs with `?token=`. The interactive API docs are served at `/docs`. The service keeps no data, so it needs no volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Browserless | `ghcr.io/browserless/chromium:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `TOKEN` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Automation

[View on Railway →](https://railway.com/deploy/browserless-1)
