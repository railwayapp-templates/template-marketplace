# Deploy SigLIP 2 | (Just Updated) Image + Text Embedding API, Zero-Shot Classifier, API Key Pre-Set on Railway

SigLIP 2 image embedding API: CLIP alternative, text search, zero-shot, CPU

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/siglip-2-or-just-updated-image-text-embe)

## About

An image embedding API turns pictures and text into vectors in one shared space, so you can search photos with a sentence, find similar images, or classify an image against labels you invent at request time. This template serves Google's SigLIP 2 (`siglip2-base-patch16-224`), a CLIP-style model, on CPU behind one authenticated HTTP API. The weights are already inside the image, an API key is generated for you at deploy, and no GPU is needed.

The service runs `google/siglip2-base-patch16-224` (Apache-2.0, 768-dimensional embeddings, 224 px input, pre-trained on WebLI) with PyTorch 2.15.0 and transformers 5.24.0 behind a small FastAPI server. `POST /embed/image` takes up to 16 images per request, as multipart `file` parts or one raw `image/*` body, and returns one L2-normalised 768-number vector per image. `POST /v1/embeddings` (alias `/embed/text`) takes `{"input": "text"}` or a list of strings and returns the OpenAI embeddings response shape, so existing clients work after changing the base URL. Image and text vectors share one space: the dot product of a text vector and an image vector is their similarity, which is what text-to-image search over a vector database needs. `POST /classify` takes one image and a list of `labels` (comma-separated or a JSON array) and returns each label's probability, best first, with no training step. SigLIP scores every label on its own with a sigmoid, so the probabilities do not add up to 1 and an image can match several labels, or none; a `softmax` over the labels is returned as well for the pick-one case. `GET /v1/models` lists the model and the limits in force.

The weights are baked into the image and verified by sha256 at build time, so nothing downloads at boot and the model is ready about 5 seconds after the container starts. The service sizes its thread pool from the container's own CPU quota, handles one request at a time so memory stays bounded, accepts JPEG, PNG, WebP, GIF, BMP and TIFF checked by their magic bytes, refuses an image over 10 MiB or 50 million pixels (`413`), and answers `415` for any other content type. Images and text are held in memory for the length of one request and are never logged or written to disk.

**Measured on Railway, 8 vCPU:** model time (the `X-Processing-Seconds` header) was **about 0.08 s** for a 640x480 or 1920x1080 JPEG embedding and **0.18 to 0.20 s** for a 5184x3456 (5 MB) classify call with two labels, which a whole request over the public URL finished in **0.8 to 1.0 s** including the upload. Embedding three short texts took **0.05 s**. Twenty concurrent 1080p image uploads finished in **2.1 s** wall clock, about **10 images per second**, and twenty concurrent requests of three texts each in **1.6 s**. The model loaded in **4.5 s**. Resident memory was **1.43 GB** after boot and peaked at **1.49 GB**.

**What it does not do.** Retrieval accuracy was not benchmarked here: the checks were that the service loads, that its image and text vectors match the Hugging Face reference processor on the same inputs (cosine similarity 0.9999995 for an image and 1.0 for a text), that a labelled photo of a bee on a flower ranks "bee on the flower" above "a car", and that bad input and bad keys are refused. This is the base model at 224 px, so fine detail and small text in a large photo are lost when it is resized; text is cut to 64 tokens. SigLIP 2 is trained on web image-text pairs, so it inherits their biases; check the model card before using it to label people. The probability numbers are uncalibrated: a good match can score 0.2, so rank labels against each other rather than against a fixed 0.5.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `siglip2` service)
- Private URL: `http://siglip2.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `siglip2` service
- Auth: send `Authorization: Bearer $API_KEY` on every route except `GET /health`; a call without the key or with a wrong one answers `401`
- Health: `GET /health` returns 200 once the model is loaded (503 while it loads)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| siglip2 | `ghcr.io/bon5co/siglip2-railway:1.0.0@sha256:909da484016f2d64fedc6e80aee51eb2c661ae65d5134428fbcafa77871316d8` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/siglip-2-or-just-updated-image-text-embe)
