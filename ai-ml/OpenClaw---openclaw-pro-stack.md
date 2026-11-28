# Deploy OpenClaw on Railway

OpenClaw Pro Stack: Open Claw browser, SearXNG and PDF OCR on Railway.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openclaw-pro-stack)

## About

**Railway resources.** Allow at least 2 GB RAM for the OpenClaw service. In our startup test the gateway alone used about 1.66 GB of resident memory before Chromium or PDF OCR. The Free and Trial limits are below that measured usage. Leave extra headroom for concurrent browser and OCR work. See [Railway plan limits](https://docs.railway.com/pricing/plans).

Deploy the official OpenClaw Control UI with private SearXNG search, headless Chromium and a persistent, OCR-enabled PDF library. Telegram, Discord and other supported channels can be added from OpenClaw when you need them. This template is intended for a single trusted owner.

| Service | Purpose |
| --- | --- |
| OpenClaw | Official version-pinned OpenClaw gateway, native Control UI, Chromium and on-demand PDF OCR. A single `/data` volume holds gateway configuration, pairings, sessions, workspaces and the SQLite PDF index. |
| SearXNG | Key-free search for OpenClaw over Railway private networking. Railway does not expose a public domain for this service. |

Chromium starts on demand. The default browser profile uses an explicit list of trusted public sites (including OpenClaw docs and GitHub). You can add a specific trusted hostname to `browser.ssrfPolicy.allowedHostnames` in OpenClaw Settings. SearXNG can still search the public web. OCR runs only during imports. Railway charges for real service usage, and your chosen LLM provider bills separately. Containerized Chromium uses the browser image's no-sandbox setting; keep the native app restricted to trusted operators. The template disables agent shell/elevated tools and browser JavaScript evaluation by default.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SearXNG | [XavTo/OpenClaw-Railway](https://github.com/XavTo/OpenClaw-Railway) (root: /searxng) | Worker |
| OpenClaw | [XavTo/OpenClaw-Railway](https://github.com/XavTo/OpenClaw-Railway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | SearXNG | 8080 | Internal port of SearXNG. OpenClaw connects to it over Railway private networking. |
| `SEARXNG_SECRET` | SearXNG | (secret) | Random secret generated uniquely for each SearXNG installation. |
| `PORT` | OpenClaw | 8080 | Internal HTTP port for the OpenClaw chat, setup page and Railway healthcheck. |
| `SEARXNG_BASE_URL` | OpenClaw | - | Private SearXNG API endpoint supplied by the included Railway service. Keep this reference. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** JavaScript, HTML, CSS, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/openclaw-pro-stack)
