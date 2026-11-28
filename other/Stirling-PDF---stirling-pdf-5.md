# Deploy Stirling PDF on Railway

Self-hosted web tools to merge, split, convert and edit PDFs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/stirling-pdf-5)

## About

[Stirling PDF](https://github.com/Stirling-Tools/Stirling-PDF) is a self-hosted web app with dozens of PDF tools: merge, split, rotate, compress, convert, add watermarks, sign, redact, run OCR and more. Files are processed on your own server.

This template runs the official `stirlingtools/stirling-pdf:latest` image with a persistent volume at `/configs` for settings. Login is off by default, so the tools are available as soon as the deploy finishes; open the generated URL and start using them. If you keep the instance public, anyone with the link can use it, so consider enabling login in the settings or keeping the URL private.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Stirling PDF | `stirlingtools/stirling-pdf:latest` | Web service |

## Configuration

- **Healthcheck:** `/api/v1/info/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/configs`

**Category:** Other

[View on Railway →](https://railway.com/deploy/stirling-pdf-5)
