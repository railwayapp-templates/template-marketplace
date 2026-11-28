# Deploy Parakeet | (Just Updated) Speech-to-Text API, OpenAI-Compatible Transcription, API Key Pre-Set on Railway

NVIDIA Parakeet speech-to-text API, OpenAI-compatible transcription, CPU

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/parakeet-or-just-updated-speech-to-text-)

## About

NVIDIA Parakeet-TDT-0.6B-v3 is an open speech recognition model that transcribes 25 European languages, with punctuation and capitalization, from one 600-million-parameter network. This template serves it as an OpenAI-compatible transcription API: send an audio or video file to `/v1/audio/transcriptions` and get back text, segments, word timestamps, SRT or WebVTT. The int8 weights are already inside the image, a bearer key is generated for you at deploy, and everything runs on CPU.

This template runs the int8 ONNX export of NVIDIA Parakeet-TDT-0.6B-v3 through onnx-asr 0.12.0 behind a small FastAPI server. `POST /v1/audio/transcriptions` takes a multipart `file` (mp3, m4a, wav, ogg, flac, webm, mp4 or anything else ffmpeg reads) and the same form fields the OpenAI SDK sends, so an OpenAI client pointed at your Railway URL works with only the base URL and key changed. `response_format` can be `json`, `text`, `verbose_json` (segments plus word timestamps), `srt` or `vtt`. The model detects the language itself, so `language` is accepted and ignored. Audio longer than 24 seconds is cut at silences with Silero VAD, so a long recording is transcribed in one call.

The weights are baked into the image, so the first request is answered from disk and no model download hides inside a request that Railway's edge would abandon after five minutes. The service sizes its ONNX Runtime thread pool from the container's own CPU quota instead of the host's core count, and handles one request at a time so memory stays bounded.

**Measured on Railway, 8 vCPU:** a 5.9 second clip took **0.29 s**, 71.5 seconds of audio took **2.0 s**, and a **29.8 minute** recording (1786.6 s of audio, 57 MB upload, VAD cut and word timestamps on) took **49.9 s** to process, 51.5 s end to end. That is about **36 seconds of audio per second of CPU time**, so a request stays far inside the five minute edge limit; `MAX_AUDIO_SECONDS` defaults to 1800 and the upload cap to 100 MB. Container memory read **2.33 GB** at peak after the 29.8 minute request (Railway `MEMORY_USAGE_GB` metric). The model loads and warms in about 1.3 s after the container starts.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `parakeet` service)
- Private URL: `http://parakeet.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `parakeet` service
- Auth: send `Authorization: Bearer $API_KEY` on every route except `GET /health`; a call without the key or with a wrong one answers `401`
- Health: `GET /health` returns 200 once the model is loaded (503 while it loads)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| parakeet | `ghcr.io/bon5co/parakeet-railway:1.0.0@sha256:fb977c532307d1b0544e0c1ddf0d2916daf0d8b037bf3759f26a81ea88ace8fa` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/parakeet-or-just-updated-speech-to-text-)
