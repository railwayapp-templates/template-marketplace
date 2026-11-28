# Deploy Obscura – Rust Headless Browser on Railway

A Rust headless browser for AI agents, web automation, and data extraction.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/template-obscura)

## About

Obscura is a headless browser built in Rust for AI agents, web automation, and data extraction. It runs JavaScript with V8, so your worker can read pages that load their content dynamically. Connect with Puppeteer or Playwright using the Chrome DevTools Protocol (CDP).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| obscura | [lifeofjer/obscura](https://github.com/lifeofjer/obscura) | Worker |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `OBSCURA_CDP_TOKEN` | (secret) |

**Category:** Automation · **Languages:** Rust, Python, HTML, JavaScript, Shell, Go, Dockerfile

[View on Railway →](https://railway.com/deploy/template-obscura)
