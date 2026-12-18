# Deploy Kokoro-FastAPI on Railway

OpenAI-compatible Kokoro text-to-speech API on CPU

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kokoro-fastapi)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/kokoro-fastapi?utm_campaign=kokoro-fastapi)

![Kokoro-FastAPI web player](https://raw.githubusercontent.com/INAPP-Mobile/kokoro-fastapi/main/assets/kokoro-webui.png)

Kokoro-FastAPI is an OpenAI-compatible text-to-speech API around the Kokoro-82M model (5.8k+ GitHub stars, Apache-2.0): `POST /v1/audio/speech` with 50+ voices, streaming, SSML, caption timestamps, websocket routes, and a readalong web player. This template deploys v0.10.0 pinned by digest on CPU — model and voices baked into the image, zero-field deploy form, no database and no volume to manage.

This template wraps the official upstream CPU image (`ghcr.io/remsky/kokoro-fastapi-cpu` v0.10.0), pinned by digest. The stock entrypoint re-downloads the model on every boot even though the weights are baked in; this wrapper skips that, pins CPU inference, and quiets the default DEBUG logging, so boots are fast and deterministic with no Hugging Face dependency.

What gets deployed:

- **kokoro-fastapi** — Kokoro-FastAPI v0.10.0, image pinned by digest, model and voice packs baked in
- **Web player** — try voices in the browser at `/web/`; interactive API docs at `/docs`
- **Zero-field form** — nothing to fill in; optional `API_KEY` lockdown can be set on the service after deploying
- **No persistence needed** — stateless synthesis, nothing to back up or migrate

First boot loads the model into memory — give it a minute before the first synthesis. Expect roughly 2.3 GB RAM with the model loaded (measured); Hobby plan or above required — small 0.5–1 GB plans will OOM. Synthesis is CPU-bound and synchronous per worker.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| kokoro-fastapi | [INAPP-Mobile/kokoro-fastapi](https://github.com/INAPP-Mobile/kokoro-fastapi) | Web service |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/kokoro-fastapi)
