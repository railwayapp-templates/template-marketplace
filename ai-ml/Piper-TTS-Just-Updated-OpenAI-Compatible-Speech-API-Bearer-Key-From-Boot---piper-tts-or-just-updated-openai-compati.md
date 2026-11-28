# Deploy Piper TTS | (Just Updated) OpenAI-Compatible Speech API, Bearer Key From Boot on Railway

Piper text-to-speech OpenAI-compatible API with generated bearer key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/piper-tts-or-just-updated-openai-compati)

## About

**Built for an LLM agent to deploy and use.** There is nothing to fill in: the API key is generated at deploy time, every speech request needs it, a voice is already installed, and the contract below lists every URL and variable name with one script that checks health, auth and a real synthesis.

Piper is a fast, local neural text-to-speech engine that runs on CPU with no GPU and no external API. This template runs Piper 1.8 behind a small server that speaks the OpenAI speech API, so any client that can call `/v1/audio/speech` can use it by changing the base URL and the key.

This template runs one service, built from the public wrapper [bon5co/piper-railway](https://github.com/bon5co/piper-railway) (piper-tts `1.8.0`, pinned by digest), with the volume at `/data`. Piper's own HTTP server has no authentication, so a public URL would let anyone use your CPU. Here every request under `/v1/` needs `Authorization: Bearer` plus the value of `API_KEY`; anything else gets 401. Only `/healthz` is open, and it returns 200 once the default voice is loaded.

The image ships one voice, `en_US-ljspeech-high` (trained on the public-domain LJ Speech dataset), and copies it onto the volume at first boot. Add more by setting `EXTRA_VOICES` to a comma separated list of Piper voice names such as `en_GB-alan-medium,de_DE-thorsten-medium` and redeploying, or by copying a voice's `.onnx` and `.onnx.json` files into `/data/voices`. Check each added voice's licence: some datasets are non-commercial. ONNX Runtime thread pools are sized from the container's CPU quota, not the host's core count, so synthesis does not slow down on a shared host. Output formats are `wav`, `pcm`, `mp3`, `opus`, `aac` and `flac`.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN`, on the `piper` service (set `PIPER_URL` to it, no trailing slash)
- Private URL: `http://piper.railway.internal:8080` (key required)
- Credentials: the key is in `API_KEY` (on the `piper` service)
- Auth: send `Authorization: Bearer API_KEY` on every `/v1/` request; a missing or wrong key gets 401
- Health: `GET /healthz` returns 200 with no credentials once the default voice is loaded

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| piper | `ghcr.io/bon5co/piper-railway:1.8.0@sha256:9c497a7da3516d5b4277d5bb5caae579217f260f9d11fad49e7880e5f81d3ba5` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/piper-tts-or-just-updated-openai-compati)
