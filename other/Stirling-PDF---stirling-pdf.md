# Deploy Stirling-PDF on Railway

Deploy and Host Stirling-PDF with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/stirling-pdf)

## About

Stirling-PDF is a powerful open-source PDF manipulation platform with 50+ tools for merging, splitting, converting, OCR, signing, and more. All processing happens on your server—no documents are sent to external services. This template deploys with built-in authentication to protect your instance.

This template deploys Stirling-PDF as a single service with:

- **PDF Processing**: 50+ tools for all your PDF manipulation needs
- **REST API**: Full API access with Swagger documentation for automation
- **Built-in Authentication**: Native login system with configurable admin credentials
- **Persistent Storage**: Railway volume for configs, logs, and OCR language data

Railway volumes ensure your configuration, pipelines, logs, and OCR data persist across redeployments.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| StirlingPDF | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/stirling-pdf/app) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Stirling-PDF listens on. Must match the public domain port. |
| `UI_APPNAME` | Stirling-PDF | App name shown in the browser tab and on the login page. |
| `METRICS_ENABLED` | true | Expose usage and health metrics endpoints for admins. |
| `UI_APPNAMENAVBAR` | Stirling-PDF | App name shown in the navigation bar. |
| `SYSTEM_MAXFILESIZE` | 100 | Maximum upload size in MB. |
| `SECURITY_ENABLELOGIN` | (secret) | Require login for the web UI and API. |
| `SYSTEM_DEFAULTLOCALE` | en-US | Default UI language, for example en-US or de-DE. |
| `DOCKER_ENABLE_SECURITY` | true | Enables Stirling-PDF security features (login, users, API key). Keep true. |
| `SYSTEM_ENABLEANALYTICS` | false | Send anonymous usage analytics to Stirling-PDF. false also skips the analytics prompt on first login. |
| `SECURITY_CUSTOMGLOBALAPIKEY` | - | API key for the REST API, sent in the X-API-KEY header. Auto-generated. |
| `SECURITY_INITIALLOGIN_PASSWORD` | (secret) | Password of the first admin user. Auto-generated; read it here after deploy. |
| `SECURITY_INITIALLOGIN_USERNAME` | (secret) | Username of the first admin user. |

## Configuration

- **Healthcheck:** `/api/v1/info/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Python, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/stirling-pdf)
