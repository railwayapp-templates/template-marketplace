# Deploy Cap v4 Self-Hosted CAPTCHA (Proof-of-Work) on Railway

Private proof-of-work CAPTCHA with dashboard, site keys, analytics, Valkey.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cap-v4-self-hosted-captcha-proof-of-work)

## About

Cap is an open-source, privacy-friendly CAPTCHA you host yourself. Instead of picking traffic lights, the visitor's browser solves a small proof-of-work puzzle in the background, and your backend checks the token with Cap. This community template runs Cap 4.0.13 (capd) with its dashboard, analytics and a password-protected Valkey.

Cap's server (capd) answers the widget's challenge requests, verifies tokens for your backend through a reCAPTCHA-style `siteverify` endpoint, and has a dashboard for site keys, live events, rules and settings. It keeps keys, sessions and rate-limit counters in Valkey and analytics events in DuckDB on its own volume. This template generates the dashboard key and the Valkey password at deploy, waits for Valkey before starting Cap, fixes the volume permissions for Cap's unprivileged user, and sets Cap to read the visitor's IP from Railway's edge so rate limits work per visitor. Nothing to fill in.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Valkey | [baranberkay96/cap-captcha-railway](https://github.com/baranberkay96/cap-captcha-railway) (branch: main) (root: /services/valkey) | Database |
| Cap | [baranberkay96/cap-captcha-railway](https://github.com/baranberkay96/cap-captcha-railway) (branch: main) (root: /services/cap) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `VALKEY_PASSWORD` | Valkey | (secret) | Valkey password, generated at deploy (letters and digits keep VALKEY_URL valid). Cap references it. |
| `PORT` | Cap | 3000 | Port Cap listens on (healthcheck and public domain target). |
| `CAP_URL` | Cap | - | Public base URL. Widget endpoint: {CAP_URL}/{site-key}/ ; backend check: {CAP_URL}/{site-key}/siteverify. |
| `ADMIN_KEY` | Cap | - | Dashboard password, generated at deploy. 12+ characters (32+ recommended). Shorter or empty locks the dashboard. |
| `VALKEY_URL` | Cap | - | Valkey connection over the private network: site keys, settings, sessions, rate limits. |
| `CAP_PRIVATE_URL` | Cap | - | Private base URL for siteverify calls from services in this project (no egress). |
| `CAP_CLIENT_IP_HEADER` | Cap | x-forwarded-for | Header with the visitor IP, saved once to Instance settings > Visitor location on first start. Empty = skip. |

## Configuration

- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/usr/src/app/data`

**Category:** Authentication · **Tags:** cap, captcha, proof-of-work, recaptcha-alternative, hcaptcha-alternative · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/cap-v4-self-hosted-captcha-proof-of-work)
