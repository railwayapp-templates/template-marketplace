# Deploy PaddleOCR | (Just Updated) OCR API for Images and PDFs, Weights Baked In, API Key Pre-Set on Railway

PaddleOCR PP-OCRv6 text recognition API for images and PDFs, API key set

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paddleocr-or-just-updated-ocr-api-for-im)

## About

PaddleOCR is the open-source OCR toolkit from Baidu's PaddlePaddle team. This template serves its current PP-OCRv6 text detection and recognition models as one HTTP API: upload a scan, a photo or a PDF and get back the text, a confidence score for every line and the box it sits in. The weights are already inside the image, a bearer key is generated for you at deploy, and everything runs on CPU.

This template runs PaddleOCR 3.7.0 with PaddlePaddle 3.3.1 behind a small FastAPI server. `POST /ocr` takes a multipart `file` (PNG, JPEG, WebP, TIFF, BMP or PDF) and returns `text`, a per-page `pages` array and, for every line, `text`, `confidence`, an axis-aligned `box` and the four-point `polygon`. PDFs are rendered page by page with pdfium, so a scanned PDF and a photographed receipt go through the same call.

All three PP-OCRv6 sizes (medium, small, tiny) and the page-orientation model are baked into the image, so the first request is answered from disk and no model download hides inside a request that Railway's edge would abandon after five minutes. The default is the **small** tier; set `OCR_TIER` to `medium` for a little more accuracy or `tiny` for speed. The service sizes its thread pool from the container's own CPU quota instead of the host's core count, which a container otherwise oversubscribes. Requests are processed one at a time so memory stays bounded.

**Measured on Railway, 8 vCPU, one dense A4 page (53 lines, 1240 by 1754 pixels):** small tier **28.6 to 30.3 s** per page and **85.9 s** for a three-page PDF; medium tier **55 s** per page and **158 s** for the same three pages. Measured locally on 4 vCPU, resident memory peaked at **1.65 GB** (small tier, three-page PDF) and **2.25 GB** (medium tier, one page); a 2 GB container was OOM-killed on the three-page PDF. Give the service **4 GB of RAM**. A page of sparse text is far quicker than a dense one. Because of the five minute edge limit the number of PDF pages per request is capped (`MAX_PAGES`: 8 for small, 4 for medium, 20 for tiny) and a longer PDF is read in slices with `first_page`; the response carries `next_page` until the document ends.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `paddleocr` service)
- Private URL: `http://paddleocr.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `paddleocr` service
- Auth: send `Authorization: Bearer $API_KEY` on every route except `GET /health`; a call without the key or with a wrong one answers `401`
- Health: `GET /health` returns 200 once the model is loaded (503 while it loads)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| paddleocr | `ghcr.io/bon5co/paddleocr-railway:1.0.0@sha256:a6362c9acf550f73ce60ec2b739cbf20c1f9c0f7b332d7fa9c2bc749b990b98d` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/paddleocr-or-just-updated-ocr-api-for-im)
