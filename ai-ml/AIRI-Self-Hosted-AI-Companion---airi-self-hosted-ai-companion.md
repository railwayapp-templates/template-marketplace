# Deploy AIRI Self-Hosted AI Companion on Railway

AIRI self-hosted AI companion with avatars, local chat and voice.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/airi-self-hosted-ai-companion)

## About

AIRI is a self-hosted AI companion for the browser, with Live2D and VRM avatars, text chat, microphone input, and spoken replies. This one-click Railway template runs the AIRI web app, its API, and all inference services in your project. No external AI API keys are required.

Six services run in one Railway project. AIRI exposes a single public HTTPS endpoint. The model engines, database, session store, and object store use private networking. Models download on first boot and are cached on persistent volumes. Chat, transcription, and speech synthesis run on CPU.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Storage | `rustfs/rustfs:1.0.5` | Database |
| Ollama | `ollama/ollama:0.13.5` | Database |
| Redis | `redis:7.4.9-alpine` | Database |
| Voice | `ghcr.io/speaches-ai/speaches:0.9.0-rc.3-cpu` | Database |
| AIRI | [XavTo/airi-web-railway](https://github.com/XavTo/airi-web-railway) (branch: full-selfhost) | Web service |
| Postgres | `ghcr.io/tensorchord/vchord-postgres:pg18-v1.0.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Storage | 9000 | Private RustFS S3 API port. |
| `RUSTFS_ADDRESS` | Storage | [::]:9000 | Private listen address for the RustFS S3 API. |
| `RUSTFS_VOLUMES` | Storage | /data/airi | Persistent directory for uploaded media objects. |
| `RUSTFS_ACCESS_KEY` | Storage | airi-app | Access key ID that AIRI uses for signed storage requests. |
| `RUSTFS_SECRET_KEY` | Storage | (secret) | Generated secret for RustFS request signing. |
| `RUSTFS_CONSOLE_ENABLE` | Storage | false | Controls the RustFS management console. The default keeps it disabled. |
| `PORT` | Ollama | 11434 | Private Ollama HTTP port. |
| `OLLAMA_HOST` | Ollama | [::]:11434 | Private Ollama bind address and port. |
| `OLLAMA_MODEL` | Ollama | qwen2.5:1.5b | Ollama model pulled on first boot. Use a local model that fits the service memory. |
| `OLLAMA_MODELS` | Ollama | /root/.ollama/models | Persistent directory for downloaded Ollama model weights. |
| `OLLAMA_NO_CLOUD` | Ollama | 1 | Disables Ollama cloud features for this template. |
| `OLLAMA_KEEP_ALIVE` | Ollama | 2m | How long an idle model stays loaded before Ollama frees its memory. |
| `OLLAMA_NUM_PARALLEL` | Ollama | 1 | Number of concurrent requests Ollama processes per model. |
| `OLLAMA_CONTEXT_LENGTH` | Ollama | 4096 | Maximum context length for the default chat model, in tokens. |
| `OLLAMA_MAX_LOADED_MODELS` | Ollama | 1 | Maximum number of models Ollama keeps loaded at once. |
| `PORT` | Redis | 6379 | Private Redis port. |
| `REDIS_PASSWORD` | Redis | (secret) | Generated password for the Redis session store. |
| `PORT` | Voice | 8000 | Private HTTP port of the Speaches service. |
| `ENABLE_UI` | Voice | false | Controls the optional Speaches UI. The default keeps it disabled. |
| `STT_MODEL` | Voice | Systran/faster-whisper-base | Multilingual Faster Whisper repository used for speech recognition. |
| `TTS_MODEL` | Voice | speaches-ai/Kokoro-82M-v1.0-ONNX | Kokoro ONNX repository used for speech synthesis. |
| `TTS_VOICE` | Voice | ff_siwis | Kokoro voice preset. The default ff_siwis is a French voice. |
| `HF_HUB_CACHE` | Voice | /data/hub | Persistent cache for public model weights downloaded from Hugging Face. |
| `UVICORN_HOST` | Voice | :: | Private listen address for the voice server. |
| `UVICORN_PORT` | Voice | 8000 | Port that the Uvicorn voice server binds to. |
| `PRELOAD_MODELS` | Voice | - | List of speech models downloaded at startup, built from the STT and TTS references. |
| `WHISPER__COMPUTE_TYPE` | Voice | int8 | Whisper compute precision. The default int8 lowers CPU memory use. |
| `WHISPER__INFERENCE_DEVICE` | Voice | cpu | Device used for Whisper inference. The template defaults to CPU. |
| `PORT` | AIRI | 8080 | HTTP port for AIRI’s public HTTPS gateway. |
| `REDIS_URL` | AIRI | - | Private authenticated Redis connection for sessions and coordination. |
| `STT_MODEL` | AIRI | - | Default speech recognition model supplied by Voice. |
| `TTS_MODEL` | AIRI | - | Default speech synthesis model supplied by Voice. |
| `TTS_VOICE` | AIRI | - | Default voice preset supplied by Voice. |
| `APP_SECRET` | AIRI | (secret) | Generated key for authentication and encryption. Keep it with the database when backing up or restoring. |
| `OWNER_EMAIL` | AIRI | owner@example.net | Email address used to sign in to the local owner account. No email is sent. |
| `S3_UPSTREAM` | AIRI | - | Private host and port of the RustFS object store. |
| `DATABASE_URL` | AIRI | - | Private PostgreSQL connection for accounts and synced AIRI data. |
| `OLLAMA_MODEL` | AIRI | - | Default chat model supplied by the Ollama service. |
| `OWNER_PASSWORD` | AIRI | (secret) | Password generated for the owner’s first sign-in. Changing this variable does not replace an existing account password. |
| `VOICE_UPSTREAM` | AIRI | - | Private host and port of the Speaches voice server. |
| `OLLAMA_UPSTREAM` | AIRI | - | Private host and port of the Ollama chat server. |
| `AWS_ACCESS_KEY_ID` | AIRI | - | RustFS access key ID used to sign requests for uploaded media. |
| `AWS_SECRET_ACCESS_KEY` | AIRI | (secret) | Generated RustFS signing secret, referenced from Storage. |
| `PORT` | Postgres | 5432 | Private PostgreSQL port. |
| `POSTGRES_DB` | Postgres | airi | Name of the database created on first boot. |
| `POSTGRES_USER` | Postgres | (secret) | Database role for AIRI. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated password for the PostgreSQL role. |

## Configuration

- **Volume:** `/data`
- **Start command:** `/bin/bash -c '#!/usr/bin/env bash
set -euo pipefail
: "${OLLAMA_MODEL:=qwen2.5:1.5b}"
ollama serve &
pid=$!
trap '\''kill "$pid" 2>/dev/null || true'\'' EXIT
trap '\''exit 0'\'' INT TERM
# The server inherited the private-network binding. Use its loopback for CLI calls.
export OLLAMA_HOST=http://127.0.0.1:11434
until ollama list >/dev/null 2>&1; do
  kill -0 "$pid"
  sleep 2
done
if ! ollama show "$OLLAMA_MODEL" >/dev/null 2>&1; then
  ollama pull "$OLLAMA_MODEL"
fi
wait "$pid"
'`
- **Volume:** `/root/.ollama`
- **Start command:** `/bin/sh -ec 'exec redis-server --appendonly yes --requirepass "$REDIS_PASSWORD"'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/airi-self-hosted-ai-companion)
