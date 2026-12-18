# Deploy Whisper ASR API (CPU, API Key) on Railway

Speech to text API on CPU with OpenAI compatible routes and an API key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/whisper-asr-api-cpu-api-key)

## About

Whisper ASR Webservice is an open source, self hosted speech recognition API built on OpenAI Whisper. Send an audio or video file and get back a transcript, a translation to English, subtitles (SRT, VTT) or the detected language. It speaks the OpenAI audio API, so the OpenAI SDKs and apps built for OpenAI work by changing the base URL.

This template runs the official `onerahmet/openai-whisper-asr-webservice:v2.0.1` CPU image as one service with the faster_whisper engine, the `base` model and int8 weights, which is the fastest and lightest combination on CPU. The model is downloaded once on the first boot into a volume at `/root/.cache`, so redeploys load it from disk. An API key is generated on deploy and required on every API route, so your public URL never transcribes for strangers. Upload size and queue length limits are on by default to protect memory.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Whisper ASR | `onerahmet/openai-whisper-asr-webservice:v2.0.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 9000 | Port Railway's healthcheck and edge proxy probe. The image always listens on 9000 (a --port CLI flag, not an env var), so keep this at 9000. |
| `API_KEY` | (secret) | Generated API key. Every API endpoint (/asr, /detect-language, /v1/*) returns 401 unless the request sends it as 'Authorization: Bearer <key>' or 'X-API-Key: <key>'. /health and the Swagger docs stay public. Use it as the api_key in OpenAI SDKs. |
| `ASR_MODEL` | base | Whisper model: tiny, base, small, medium, large-v3, turbo, distil-large-v3, or a Hugging Face repo id of a CTranslate2 model. base fits Hobby plan RAM; small and larger need several GB. |
| `LOG_LEVEL` | INFO | Optional. DEBUG, INFO, WARNING or ERROR. INFO logs model loading time and one line per request. |
| `ASR_DEVICE` | cpu | Compute device. Railway has no GPUs, so keep cpu. |
| `ASR_ENGINE` | faster_whisper | Inference engine: faster_whisper (CTranslate2, fastest on CPU and lowest RAM), openai_whisper or whisperx. faster_whisper is the upstream default since v2.0.0. |
| `ASR_MODEL_PATH` | /root/.cache/whisper | Where models are downloaded. It is on the /root/.cache volume, so redeploys load the model from disk instead of downloading it again. |
| `ASR_CPU_THREADS` | - | Optional. CPU threads for faster_whisper and whisperx (upstream default 4). Raise it on plans with more vCPUs for faster transcription. |
| `ASR_QUANTIZATION` | int8 | Weight precision for faster_whisper: int8 (fastest and smallest on CPU), float16 or float32. |
| `CORS_ALLOW_ORIGINS` | - | Optional. Comma separated origins allowed to call the API from a browser, e.g. https://app.example.com. Leave unset for server side clients. |
| `MAX_UPLOAD_SIZE_MB` | 100 | Uploads larger than this are rejected with 413 while being received. Upstream default is unlimited; a cap protects RAM on a public endpoint. |
| `MODEL_IDLE_TIMEOUT` | 0 | Optional. Unload the model after this many idle seconds to free RAM (it reloads from the volume on the next request). 0 keeps it loaded. |
| `MAX_PENDING_REQUESTS` | 4 | The model processes one request at a time and every waiting request holds its decoded audio in RAM. Requests beyond this are rejected with 503. Upstream default is unlimited. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.cache`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/whisper-asr-api-cpu-api-key)
