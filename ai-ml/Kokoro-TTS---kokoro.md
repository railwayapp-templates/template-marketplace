# Deploy Kokoro TTS on Railway

OpenAI-compatible text-to-speech voice API, 54 voices. Fits 0.5 GB of RAM.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kokoro)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/kokoro?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=kokoro)

[Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) is an open-weight text-to-speech model: 82 million parameters, natural voices, and small enough to run on a CPU. This template serves it behind an OpenAI-compatible speech API, so any app or SDK that talks to `/v1/audio/speech` works by changing its base URL. It runs on a 0.5 GB service with no GPU.

One service, no database, no volume. The image carries the Kokoro v1.0 model as ONNX in two precisions and picks one from the memory your service has: the 8-bit model under 2 GB, the full-precision model at 2 GB or more. Nothing is downloaded at boot, so a deploy is ready in seconds. Requests need the generated `API_KEY`. The server sizes its work to the service's memory limit and hands memory back after each request, so it idles at about 260 MB on Railway's meter.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| kokoro-tts | `ghcr.io/two-workspaces/kokoro-tts:100e797` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port of the API. Do not change. |
| `API_KEY` | (secret) | The key clients send as `Authorization: Bearer <key>`. Generated on deploy; replace it with your own if you like. |
| `DEFAULT_VOICE` | af_heart | Voice used when a request names none or an OpenAI voice with no Kokoro namesake. `GET /v1/audio/voices` lists all 54. |
| `MAX_INPUT_CHARS` | 4096 | Longest text one request may send. 4096 is OpenAI's own limit. |
| `MODEL_PRECISION` | auto | `auto` picks the 8-bit model under 2 GB of RAM and the full-precision model at 2 GB or more. Force one with `int8` or `fp32`. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/kokoro)
