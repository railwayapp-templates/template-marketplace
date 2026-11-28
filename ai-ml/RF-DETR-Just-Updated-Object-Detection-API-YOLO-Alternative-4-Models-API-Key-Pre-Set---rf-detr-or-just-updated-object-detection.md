# Deploy RF-DETR | (Just Updated) Object Detection API, YOLO Alternative, 4 Models, API Key Pre-Set on Railway

RF-DETR object detection API: YOLO alternative, COCO boxes, CPU, Apache-2.0

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rf-detr-or-just-updated-object-detection)

## About

An object detection API finds the things in a picture and tells you where they are: send an image, get back a box, a label and a confidence score for every person, car, dog, chair or cup it sees. This template serves Roboflow's RF-DETR, a real-time detection transformer and the usual Apache-2.0 alternative to YOLO models, on CPU behind one authenticated HTTP API. The Nano, Small, Medium and Large weights are already inside the image, an API key is generated for you at deploy, and no GPU is needed.

The service runs the `rfdetr` 1.12.1 package with PyTorch 2.15.0 behind a small FastAPI server. All four COCO detection models are baked into the image: Nano (48.4 COCO AP50:95, 384 px input), Small (53.0, 512 px), Medium (54.7, 576 px) and Large (56.5, 704 px), figures from the upstream README. `POST /detect` takes up to 8 images per request, as multipart `file` parts or one raw `image/*` body, and returns for each image its width and height and a list of `detections`, each with a COCO `label` (80 classes, from `person` to `toothbrush`), a `class_id`, a `score` and a `box` of `[x1, y1, x2, y2]` pixels in the image you sent, highest score first. Three optional fields tune a call, as query parameters or form fields: `model` (`nano`, `small`, `medium` or `large`, default `medium`), `threshold` (0 to 1, default 0.5) and `classes` (comma-separated COCO names to keep, for example `person,car`; an unknown name is a `422`). `GET /v1/models` lists the four models, the 80 class names and the limits in force.

The weights are verified by sha256 at build time, so nothing downloads at boot and the default model is ready about 8 seconds after the container starts; the other three load on their first request, about 1 to 3 seconds each. The service sizes its thread pool from the container's own CPU quota, handles one request at a time so memory stays bounded, accepts JPEG, PNG, WebP, GIF, BMP and TIFF checked by their magic bytes, refuses an image over 10 MiB or 50 million pixels (`413`), and answers `415` for any other content type. Images are held in memory for the length of one request and are never logged or written to disk. Only the Apache-2.0 detection checkpoints are shipped: the optional `rfdetr[plus]` models (PML 1.0 licence) and Ultralytics YOLO (AGPL-3.0) are not part of this image.

**Measured on Railway, 8 vCPU** (the `X-Processing-Seconds` header, one 810x1080 photo resized to three sizes, second call onward): model time was **0.10 to 0.31 s** for Nano, **0.15 to 0.43 s** for Small, **0.20 to 0.78 s** for Medium and **0.23 to 1.01 s** for Large, from a 640x480 up to a 4000x3000 JPEG (1.9 MB); the first call after a restart or the first call to a model is slower (Nano 1.6 s, Large 2.3 s) while it warms up. A whole request over the public URL, upload included, took **0.3 to 1.3 s**. Twenty concurrent 1920x1080 uploads to the Medium model finished in **5.1 s**, about **4 images per second**. Resident memory was **634 MB** after boot with only the default model loaded and peaked at **1.34 GB** with all four loaded.

**What it does not do.** Detection accuracy was not benchmarked here: the checks were that the weights load, that a street photo of a bus and four people returns one bus (0.95) and four people (0.89 to 0.95) from the Medium and Large models, and that bad input and bad keys are refused. It finds the 80 COCO classes and nothing else; it cannot be fine-tuned from this API. The boxes are the model's raw output at a fixed square input size (the image is resized to it), so small objects in a very large photo are lost. There is no segmentation, tracking or video endpoint, only still images. COCO labels carry the biases of the dataset; check them before using detections of people for anything that affects a person.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `rfdetr` service)
- Private URL: `http://rfdetr.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `rfdetr` service
- Auth: send `Authorization: Bearer $API_KEY` on every route except `GET /health`; a call without the key or with a wrong one answers `401`
- Health: `GET /health` returns 200 once the default model is loaded (503 while it loads)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| rfdetr | `ghcr.io/bon5co/rfdetr-railway:1.0.0@sha256:2e6afebd609b23ae4301204d2901898e7c06dabe17b968949c2fdbbfc7dab1b7` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/rf-detr-or-just-updated-object-detection)
