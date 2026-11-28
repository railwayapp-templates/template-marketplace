# Deploy Florence-2 | (Just Updated) Vision API: Image Captioning, OCR, Object Detection, API Key Pre-Set on Railway

Microsoft Florence-2 vision API: image captioning, OCR, object detection

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/florence-2-or-just-updated-vision-api-im)

## About

Microsoft Florence-2 is an open vision foundation model with MIT weights: it describes an image, reads the text in it, finds and labels objects, and outlines a named thing, all from one small model that runs on CPU. This template serves Florence-2 base and large behind one authenticated JSON API: post an image, get back a caption, the text, boxes or a polygon. The weights are already inside the image, an API key is generated for you at deploy, and no GPU is needed.

This template runs the Florence-2 checkpoints `florence-community/Florence-2-base` (0.23B) and `florence-community/Florence-2-large` (0.77B) with `transformers` 5.23.0 and PyTorch on CPU behind a small FastAPI server. The native `transformers` classes are used, so no remote model code is executed. `POST /v1/caption` returns a `short`, `detailed` or `long` caption. `POST /v1/ocr` returns the text of the image, and with `boxes=true` one quadrilateral per line. `POST /v1/detect` returns labelled boxes for the objects in the image (`mode` `objects`, `dense` or `proposals`), or the box of a phrase you send as `phrase`. `POST /v1/segment` returns the polygon outline of the thing named in `phrase`. Send the image as a multipart `file` or as a base64 `image` in a JSON body; pick `model` (default `florence-2-large`) and `num_beams` (1 to 5) per request. `GET /v1/models` lists the models.

The weights are baked into the image, so the first request is answered from disk and no model download hides inside a request that Railway's edge would abandon after five minutes. The service sizes its PyTorch thread pool from the container's own CPU quota instead of the host's core count, handles one request at a time so memory stays bounded, and refuses an image above 20 MB or 50 million pixels.

**Measured on Railway, 8 vCPU, 8 GB container:** a caption took **3.3 s** on Florence-2 large and **1.1 s** on base (a `long` caption 5.9 s and 2.0 s); object detection, phrase grounding and segmentation took **3.1 to 3.8 s** on large and **1.0 to 1.3 s** on base; OCR of a full 1600 x 2000 page of 45 text lines took **23.7 s** on large and **8.8 s** on base, and with line boxes **43.6 s** and **16.0 s**. The slowest request measured, a dense page with line boxes at `num_beams=5` on large, took **52.7 s**, far inside the five minute edge limit. A 4000 x 3000 JPEG of 9 MB captioned in 4.1 s end to end against 3.4 s for an 800 x 500 image (the model's own time was the same, 3.2 s; the extra is upload and decode). The default model loads in about 7 s after the container starts, and the process peak resident memory after all of those requests read **5.5 GB** (`peak_rss_mb` on `/health`). Quality is the model's own and was not benchmarked here. One timing outlier is not explained: a segmentation of a named phrase on the base model took 24 s on both runs, against 3.3 s on large, so use large for `/v1/segment`.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `florence` service)
- Private URL: `http://florence.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `florence` service
- Auth: send `Authorization: Bearer $API_KEY` on every route except `GET /health`; a call without the key or with a wrong one answers `401`
- Health: `GET /health` returns 200 once the model is loaded (503 while it loads)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| florence | `ghcr.io/bon5co/florence-railway:1.0.0@sha256:60fe69f0130518ae3bcffe3f1d2eb8711ea5da33c3c7bf3393440806ddf3b101` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/florence-2-or-just-updated-vision-api-im)
