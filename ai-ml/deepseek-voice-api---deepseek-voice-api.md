# Deploy deepseek-voice-api on Railway

Hosted TTS + 21-language ASR API on DeepSeek - two endpoints, no GPU

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deepseek-voice-api)

## About

Deploying this template provisions exactly one Railway service: a Docker container built
from the [public repo](https://github.com/lNamelessl/deepseek-voice-api)
(`python:3.12-slim` + pinned `fastapi`/`uvicorn`/`httpx`/`python-multipart`, non-root
user). Railway assigns a public domain automatically and health-checks `/health` (restart
on failure, up to 10 retries). The template ships exactly one required deploy-form
variable, `DEEPSEEK_API_KEY`; there are no databases, volumes, or other variables, and no
persistent state — a restart loses nothing. The container itself is tiny (pure-Python
dependencies only) and stays cheap because synthesis and recognition run upstream at
DeepSeek, not in your container.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| deepseek-voice-api | [lNamelessl/deepseek-voice-api](https://github.com/lNamelessl/deepseek-voice-api) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `DEEPSEEK_API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/deepseek-voice-api)
