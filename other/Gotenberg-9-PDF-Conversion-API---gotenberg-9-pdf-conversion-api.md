# Deploy Gotenberg 9 PDF Conversion API on Railway

HTML, URL, Markdown and Office to PDF API with basic auth enabled.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gotenberg-9-pdf-conversion-api)

## About

Gotenberg is an open-source API that converts HTML, URLs, Markdown and Office documents (Word, Excel, PowerPoint and about 100 other formats) to PDF, and merges, splits, stamps, signs and converts PDFs. This template runs Gotenberg 9.10.0 with HTTP basic auth switched on and a generated password.

> Community template, not affiliated with the Gotenberg project.

Gotenberg is a stateless Go server that drives Chromium (HTML, URL and Markdown to PDF) and LibreOffice (Office documents to PDF) inside one container. Your app sends a multipart form to a route such as `/forms/chromium/convert/html` and gets the PDF back in the response.

Upstream Gotenberg has no authentication by default, so a public instance converts documents for anyone and can be pointed at internal URLs. This template turns on Gotenberg's built-in basic auth with a generated password: every route except `/health` requires it. A small start script checks the variables first, so a mistyped value never crashes the deploy and an unusable password locks the API instead of opening it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Gotenberg | [baranberkay96/gotenberg-railway](https://github.com/baranberkay96/gotenberg-railway) (branch: main) (root: /services/gotenberg) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | HTTP port Gotenberg listens on (public domain target and healthcheck). |
| `LOG_LEVEL` | info | Log level: error, warn, info or debug. |
| `API_TIMEOUT` | 90s | Time limit per conversion request, e.g. 90s or 3m (upstream default 30s). |
| `API_BODY_LIMIT` | - | Optional. Maximum upload size per request, e.g. 100MB. Empty = no limit. |
| `CHROMIUM_AUTO_START` | true | Start Chromium at boot so the first HTML/URL conversion is fast. false starts it on first use (less idle RAM). |
| `API_ENABLE_BASIC_AUTH` | true | Require HTTP basic auth on every route except /health. Can only be turned off while the service has no public domain. |
| `LIBREOFFICE_AUTO_START` | true | Start LibreOffice at boot so the first Office conversion is fast. false starts it on first use (less idle RAM). |
| `GOTENBERG_API_BASIC_AUTH_PASSWORD` | (secret) | Basic-auth password, generated at deploy. 16-256 characters without spaces; anything else locks the API until fixed. |
| `GOTENBERG_API_BASIC_AUTH_USERNAME` | (secret) | Basic-auth user name (letters, digits, . _ @ -). |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Tags:** gotenberg, pdf, html-to-pdf, office-to-pdf, chromium · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/gotenberg-9-pdf-conversion-api)
