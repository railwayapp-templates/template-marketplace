# Deploy Docling Serve | (Just Updated) PDF to Markdown API With Granite-Docling VLM, OCR, API Key Pre-Set on Railway

Docling document parsing API: PDF to Markdown, OCR, Granite-Docling v2 VLM

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/toybox)

## About

Docling is IBM Research's open-source document converter: it reads PDF, DOCX, PPTX, XLSX, HTML, Markdown, images and scans and returns clean Markdown, JSON, HTML or text with the layout, tables, reading order and formulas kept. Docling Serve is its official HTTP API. This template runs it on CPU with the Granite-Docling vision-language models already inside the image, so the VLM pipeline answers offline from the first request, and an API key is generated for you at deploy.

This template deploys one service, `docling`, from `ghcr.io/bon5co/docling-serve-railway:v1`. That image follows the docling-serve **v1** line: a daily build picks up each new upstream v1.x.y release and pushes it to the same `:v1` tag, so a redeploy gets the newest v1 with nothing to maintain, and a future v2 with breaking changes is never pulled in silently. At the time of writing it carries docling-serve 1.41.0 and docling 2.155.0.

Two pipelines are ready:

- **Standard** (default): layout analysis, TableFormer table structure and OCR (RapidOCR, EasyOCR, Tesseract). Fast on CPU.
- **VLM**: one vision-language model reads each page image end to end. `granite_docling_v2_500m` (Granite-Docling v2 500M) is selected with `vlm_pipeline_preset=default`; a plain `pipeline=vlm` request uses `granite-docling-258M`. Both are baked into the image, so nothing is downloaded during a request.

The server listens on IPv4 and IPv6, so both the public domain and `docling.railway.internal` work, and it sizes its CPU thread pool from the container's own quota instead of the host's core count.

**Measured on Railway (4 vCPU container quota), docling-serve 1.41.0:** the standard pipeline converted a 4-page PDF in **19.6 s**; the VLM pipeline with Granite-Docling v2 converted one page in **48 s** (566 tokens, 12 tok/s). Measured locally, the service used **2.1 GB** of RAM after a VLM page. Railway's edge drops a request after about five minutes, so send multi-page VLM jobs to the async endpoints shown below.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `docling` service)
- Private URL: `http://docling.railway.internal:8080`
- Credentials: the `DOCLING_SERVE_API_KEY` variable of the `docling` service
- Auth: send `X-Api-Key: $DOCLING_SERVE_API_KEY` on every API route; without it or with a wrong key the API answers `401`
- Health: `GET /health` returns 200 (no key needed)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| docling | `ghcr.io/bon5co/docling-serve-railway:v1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `DOCLING_SERVE_API_KEY` | (secret) | API key; send it as the X-Api-Key header on every request |
| `DOCLING_SERVE_ENABLE_UI` | false | true serves the Gradio demo UI at /ui |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/toybox)
