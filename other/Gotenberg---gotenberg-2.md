# Deploy Gotenberg on Railway

API to convert HTML, Markdown and Office files to PDF, with basic auth

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gotenberg-2)

## About

[Gotenberg](https://github.com/gotenberg/gotenberg) is a stateless API for converting HTML, Markdown, URLs and Office documents to PDF, and for merging, splitting and transforming PDFs, using Chromium and LibreOffice.

This template runs the official `gotenberg/gotenberg:8` image on port 3000, started with basic authentication enabled so the converter is not open to the internet. The username and password are generated at deploy time: find `GOTENBERG_API_BASIC_AUTH_USERNAME` and `GOTENBERG_API_BASIC_AUTH_PASSWORD` in the service's Variables tab. Send them with every request, for example `curl --user USER:PASSWORD --form url=https://example.com https://YOUR-DOMAIN/forms/chromium/convert/url -o out.pdf`. There is no web interface; the API is documented at gotenberg.dev.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Gotenberg | `gotenberg/gotenberg:8` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `GOTENBERG_API_BASIC_AUTH_PASSWORD` | (secret) |
| `GOTENBERG_API_BASIC_AUTH_USERNAME` | (secret) |

## Configuration

- **Start command:** `gotenberg --api-enable-basic-auth`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/gotenberg-2)
