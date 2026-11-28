# Deploy Stirling PDF 3 Self-Hosted PDF Toolkit on Railway

50+ PDF tools in your browser: merge, split, OCR, convert, sign. Login on.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/stirling-pdf-3-self-hosted-pdf-toolkit)

## About

Stirling PDF is a self-hosted PDF toolkit with more than 50 tools: merge, split, compress, OCR, convert to and from Office and images, sign, redact, watermark and more, in a web interface or through a REST API. This template runs Stirling PDF 3.5 with login switched on and a generated admin password.

> Community template, not affiliated with Stirling PDF Inc.

Stirling PDF is a Java (Spring Boot) application with a React interface, bundled with LibreOffice, Tesseract/OCRmyPDF, qpdf and Ghostscript for the heavy lifting. Files are processed on your server and are not stored after processing, which makes it a private alternative to online PDF sites.

This template uses the official login-capable image and pre-creates the first admin from generated variables, so the site never shows the upstream default `admin`/`stirling` login. Settings, the user database and logs live on a Railway volume at `/configs`, so accounts and configuration survive redeploys. A global API key is generated too, for scripts and automations.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Stirling PDF | [baranberkay96/stirling-pdf-railway](https://github.com/baranberkay96/stirling-pdf-railway) (branch: main) (root: /services/stirling-pdf) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | HTTP port (public domain target and healthcheck). |
| `SHOW_SURVEY` | false | Show the upstream feedback survey. |
| `JAVA_CUSTOM_OPTS` | - | Optional extra JVM flags, e.g. -XX:MaxRAMPercentage=60. Heap is sized from the service memory limit by default. |
| `SYSTEM_MAXFILESIZE` | 2000 | Largest upload in MB. |
| `STIRLING_AOT_ENABLE` | false | Build a JVM AOT cache on first boot for faster restarts (uses extra CPU and RAM once). |
| `SECURITY_ENABLELOGIN` | (secret) | Require login. Stays on while the service has a public domain. |
| `SYSTEM_DEFAULTLOCALE` | en-US | Default interface language, e.g. en-US, de-DE, fr-FR, tr-TR. |
| `SYSTEM_GOOGLEVISIBILITY` | false | Let search engines index the login page. |
| `SECURITY_CUSTOMGLOBALAPIKEY` | - | API key for scripts (X-API-KEY header). At least 24 characters; empty disables it. |
| `SERVER_FORWARDHEADERSSTRATEGY` | NATIVE | Trust Railway's proxy headers so links and redirects use https. |
| `SECURITY_INITIALLOGIN_PASSWORD` | (secret) | First admin password, generated at deploy (12-128 characters). Change it later in Account settings. |
| `SECURITY_INITIALLOGIN_USERNAME` | (secret) | First admin user, created on the first boot only. |

## Configuration

- **Healthcheck:** `/api/v1/info/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/configs`

**Category:** Other · **Tags:** stirling-pdf, pdf, ocr, pdf-editor, document · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/stirling-pdf-3-self-hosted-pdf-toolkit)
