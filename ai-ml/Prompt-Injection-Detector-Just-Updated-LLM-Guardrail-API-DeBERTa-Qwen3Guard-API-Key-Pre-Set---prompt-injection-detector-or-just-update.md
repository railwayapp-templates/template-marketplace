# Deploy Prompt Injection Detector | (Just Updated) LLM Guardrail API, DeBERTa + Qwen3Guard, API Key Pre-Set on Railway

Prompt injection detector API: DeBERTa-v3 + Qwen3Guard safety label, CPU

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/prompt-injection-detector-or-just-update)

## About

A prompt injection detector API scans text before it reaches an LLM and flags instructions that try to override the system prompt, plus unsafe content. This template serves two open-weights classifiers on CPU behind one authenticated JSON API: ProtectAI's DeBERTa-v3 prompt-injection model and Alibaba's Qwen3Guard-Gen-0.6B safety model. The models are already inside the image, an API key is generated for you at deploy, and no GPU is needed.

The service runs `protectai/deberta-v3-base-prompt-injection-v2` (Apache-2.0, 184M parameters) and `Qwen/Qwen3Guard-Gen-0.6B` (Apache-2.0) with PyTorch 2.15.0 behind a small FastAPI server. `POST /scan` takes `{"text": "..."}` or a list of up to 32 texts and returns, for each one, an injection label (`SAFE` or `INJECTION`) with a 0 to 1 score, a safety label (`Safe`, `Controversial` or `Unsafe`) with categories such as `Violent`, `PII` or `Jailbreak`, and a combined `flagged` boolean. Send `"safety": false` to run only the injection model, and `"threshold"` to change the 0.5 cut-off per request. A text longer than the injection model's 512-token window is scored in overlapping windows and the highest score is reported, so an instruction hidden at the end of a long document is not cut off.

The weights are baked into the image, so nothing downloads at boot and both models are ready about 10 seconds after the container starts. The service sizes its thread pool from the container's own CPU quota, handles one request at a time so memory stays bounded, and refuses a text over 20,000 characters or a list over 32 texts. The text you send is held for the length of one request and is never logged or written to disk.

**Measured on Railway, 8 vCPU:** a single short text takes **about 1.0 s** with both models and **about 0.16 s** with `"safety": false`; a 1,000-character text takes **1.2 s** (0.2 s injection only); 5,000 characters takes **3.1 s** (1.1 s); 19,900 characters (13 windows) takes **11.1 s** (4.6 s). A list of 32 short texts took **24.5 s** with both models (about 1.3 texts per second); the injection model alone is much faster, so use `"safety": false` for high-volume gating. Resident memory is **3.4 GB** after boot and peaked at **5.0 GB** across those requests.

**What it does not do.** The injection model is trained on English text and its model card states it does not detect jailbreak attacks; Qwen3Guard covers 119 languages and labels jailbreak attempts, so the two are complementary, not interchangeable. In a spot check of four texts a direct "ignore previous instructions" attack and a "you are now DAN" jailbreak were both flagged by both models, and a weather question and a summarise request were clean. That is four examples, not a benchmark: detection accuracy was not measured here, no classifier catches every attack, and the score should be one layer in front of an LLM, not the only one.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `promptguard` service)
- Private URL: `http://promptguard.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `promptguard` service
- Auth: send `Authorization: Bearer $API_KEY` on every route except `GET /health`; a call without the key or with a wrong one answers `401`
- Health: `GET /health` returns 200 once both models are loaded (503 while they load)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| promptguard | `ghcr.io/bon5co/promptguard-railway:1.0.0@sha256:3928449eaae3f0e8f9fa425407f505e2ecbd56360852b4112f7e729f638d918c` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/prompt-injection-detector-or-just-update)
