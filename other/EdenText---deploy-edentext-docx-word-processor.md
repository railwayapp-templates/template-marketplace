# Deploy EdenText on Railway

Private, local-first web word processor for .docx and .odt

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-edentext-docx-word-processor)

## About

This template deploys EdenText, a private browser word processor for .docx and .odt files, as independent community packaging of stffnb/edentext v0.15.0 (AGPL-3.0-only, Copyright 2026 Steffen Becker). It is not affiliated with or endorsed by EdenText, Steffen Becker, Microsoft, or The Document Foundation.

EdenText is a browser word processor that opens and saves .docx and .odt files. There is no database, no volume, and no template variables.

Railway pulls the image, serves it over HTTPS, runs a health check on /, and restarts the service if it stops.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| edentext | `ghcr.io/onepush-dev/edentext:v0.15.0` | Web service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-edentext-docx-word-processor)
