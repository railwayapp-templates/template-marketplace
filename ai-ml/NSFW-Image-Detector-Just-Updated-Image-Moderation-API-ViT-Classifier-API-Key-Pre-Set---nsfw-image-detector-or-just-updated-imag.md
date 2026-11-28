# Deploy NSFW Image Detector | (Just Updated) Image Moderation API, ViT Classifier, API Key Pre-Set on Railway

NSFW image detection API: image moderation classifier, ViT models, CPU

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nsfw-image-detector-or-just-updated-imag)

## About

An NSFW image detector API scores an uploaded picture for adult content so you can block or blur it before other users see it. This template serves two open-weights Vision Transformer classifiers on CPU behind one authenticated HTTP API: Falconsai's `nsfw_image_detection` and AdamCodd's `vit-base-nsfw-detector`. The models are already inside the image, an API key is generated for you at deploy, and no GPU is needed.

The service runs `Falconsai/nsfw_image_detection` (Apache-2.0, ViT-base, 224 px input) and `AdamCodd/vit-base-nsfw-detector` (Apache-2.0, ViT-base, 384 px input) with PyTorch 2.15.0 behind a small FastAPI server. `POST /classify` takes one or more images, either as multipart `file` parts (up to 8 per request) or as a raw `image/*` body, and returns for each an `nsfw` probability from 0 to 1, a `normal` or `nsfw` label, a `flagged` boolean and the per-model scores. The default model is Falconsai; add `?model=adamcodd` for the second one or `?model=all` to run both and flag on the higher score, and `?threshold=0.8` to change the 0.5 cut-off per request. `GET /v1/models` lists the models and the limits in force.

The weights are baked into the image and verified by sha256 at build time, so nothing downloads at boot and both models are ready about 4 seconds after the container starts. The service sizes its thread pool from the container's own CPU quota, handles one request at a time so memory stays bounded, accepts JPEG, PNG, WebP, GIF, BMP and TIFF checked by their magic bytes, refuses an image over 10 MiB (`413`) or over 50 million pixels (`413`), and answers `415` for any other content type. Images are held in memory for the length of one request and are never logged or written to disk.

**Measured on Railway, 8 vCPU:** with the default model the model time (the `X-Processing-Seconds` header) was **about 0.08 s** for a 640x480 JPEG, **0.07 s** for 1920x1080 and **0.11 s** for 4000x3000, and a whole request over the public URL took **0.23 to 0.46 s**. AdamCodd took **0.15 to 0.23 s** per 1080p image and `?model=all` about **0.21 to 0.25 s**. The first request after boot is slower (0.5 s here). Twenty concurrent uploads of a 1080p JPEG finished in **1.7 s** wall clock, about **12 images per second** with the default model. Resident memory was **0.94 GB** after boot and peaked at **1.16 GB**.

**What it does not do.** Detection accuracy was not measured here and no explicit images were used in testing: the check was that the service loads, scores plain test images low, rejects bad input and keys, and answers in the times above. Both models are single-label classifiers: they give one NSFW probability, not categories such as nudity versus violence. The AdamCodd model card says it is trained to be restrictive (cleavage or a lot of skin scores NSFW) and reports 86% accuracy on AI-generated images against 96.5% on its own evaluation set. The Falconsai card does not describe its training data beyond "about 80,000 images", so its behaviour on drawings, medical or art images is not documented. Treat the score as a first filter and keep a human review path for anything that matters.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `nsfw-detector` service)
- Private URL: `http://nsfw-detector.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `nsfw-detector` service
- Auth: send `Authorization: Bearer $API_KEY` on every route except `GET /health`; a call without the key or with a wrong one answers `401`
- Health: `GET /health` returns 200 once both models are loaded (503 while they load)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nsfw-detector | `ghcr.io/bon5co/nsfw-detector-railway:1.0.0@sha256:7aa87885bb450a23b4e18abe79d7d6d7cecac7c4613a526e0f274d37a4841cca` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/nsfw-image-detector-or-just-updated-imag)
