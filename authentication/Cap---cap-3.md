# Deploy Cap on Railway

Self-hosted proof-of-work CAPTCHA with dashboard and analytics

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cap-3)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/cap-3?utm_campaign=cap)

![Cap dashboard (upstream screenshot)](https://raw.githubusercontent.com/INAPP-Mobile/cap/main/assets/capd-overview.webp)

Cap is a self-hosted, privacy-friendly CAPTCHA (8.7k+ GitHub stars, Apache-2.0) — proof-of-work and instrumentation challenges instead of visual puzzles or third-party tracking. One click deploys the capd server and dashboard with a Valkey companion and embedded DuckDB analytics, a generated admin key, and nothing to type on the deploy form.

This template wraps the official upstream images, pinned by digest: `tiago2/cap` v4.1.4 and `valkey/valkey` 9-alpine. It follows upstream's DuckDB compose shape — analytics in an embedded DuckDB file, no ClickHouse companion — and wires Valkey over Railway private networking.

What gets deployed:

- **cap** — capd server + dashboard, volume at `/data` (DuckDB analytics + IP databases), public domain, healthcheck `GET /health`
- **valkey** — site keys, challenges, settings, and rules with AOF persistence on its own volume; private networking only, no public domain
- **Zero-field deploy form** — `ADMIN_KEY` is a generated 48-character secret; read it from the cap service Variables tab to log in

After deploying, log in with `ADMIN_KEY`, create a site key, and set **Instance settings → Visitor location → Your proxy or CDN** to the **Nginx** preset so per-visitor rate limiting sees real client IPs behind Railway's edge. Your widget endpoint is `https://your-domain/siteKey/` and your backend verifies tokens at `/siteKey/siteverify`, the same shape reCAPTCHA uses.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| valkey | [INAPP-Mobile/cap](https://github.com/INAPP-Mobile/cap) (root: valkey) | Database |
| cap | [INAPP-Mobile/cap](https://github.com/INAPP-Mobile/cap) | Web service |

## Configuration

- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Authentication · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/cap-3)
