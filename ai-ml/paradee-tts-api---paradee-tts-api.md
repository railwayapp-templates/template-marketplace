# Deploy paradee-tts-api on Railway

OpenAI-compatible TTS: 8 MB CPU model, 4 voices, timestamps

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paradee-tts-api)

## About

Click Deploy. Railway creates one service from this repository, builds the Docker image (multi-stage `python:3.12-slim`, non-root uid 10001), bakes the weights in, runs the build-time speech gate, and starts `uvicorn` on the injected `PORT`. A public domain is provisioned automatically and `/health` gates traffic: the endpoint only returns 200 once the model has loaded and can actually speak.

There is nothing to fill in — **zero variables**. `PORT` is injected by Railway and every other setting is baked into the image.

After the deployment is green:

```bash
curl -X POST https://your-service.up.railway.app/v1/audio/speech \
  -H 'Content-Type: application/json' \
  -d '{"input":"Paradee is a small voice that runs anywhere.","voice":"af_heart","response_format":"wav"}' \
  --output speech.wav
```

The service is a single stateless container. The model files live inside the image (`/app/models/paradee_int8.onnx` plus `config.json`, both sha256-verified at build time), so there is no volume, no object storage, no database and no outbound network access at runtime (`HF_HUB_OFFLINE=1`, no Hugging Face call on boot). That also means the deploy is reproducible: the same image always speaks with the same model.

Because inference is CPU-bound and serialized, vertical scaling helps more than horizontal concurrency tricks: choose more vCPU for lower latency, or more replicas for more parallel callers. The container is sized to run on a small instance; give it at least 1 GB of memory if you expect maximum-length paragraphs.

Restart policy is `ON_FAILURE` with 10 retries, and the healthcheck is `/health` with a 300 s window — the first boot after a cold image pull is the slow part, not the model load.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| paradee-tts-api | [lNamelessl/paradee-tts-api](https://github.com/lNamelessl/paradee-tts-api) | Web service |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Python, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/paradee-tts-api)
