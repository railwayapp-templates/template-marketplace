# Deploy LFM3 on Railway

Self-host blazing-fast AI model LFM3 with ollama: 75-135+ tok/s

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lfm3)

## About

LFM3 is Liquid AI's third-generation family of small, open-weight models. They are built for specialized, on-device-class intelligence, with tool calling, structured output and long context. This template runs LFM3 on Ollama and puts an authentication proxy in front of it, so you get a private, API-key-protected LLM endpoint.

Hosting LFM3 means running an Ollama server that loads the model and serves an HTTP API. Left open, that API accepts requests from anyone who finds the URL. This template deploys two services. The LFM3 service runs Ollama and keeps the model weights. The Auth Proxy is the only public entry point, and it rejects any request that lacks the correct API key. The proxy forwards valid requests to LFM3 over Railway's private network. Ports, the API key and the internal routing are all configured automatically, so you can deploy and start sending requests straight away.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Auth Proxy | [FraglyG/CaddyAuthProxy](https://github.com/FraglyG/CaddyAuthProxy) | Web service |
| LFM3 | `ollama/ollama` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Auth Proxy | 80 | The port the auth proxy runs on |
| `API_KEY` | Auth Proxy | (secret) | Your API key for accessing the auth proxy |
| `TARGET_PORT` | Auth Proxy | - | The port of the target service |
| `TARGET_DOMAIN` | Auth Proxy | - | The domain for the target service |
| `PORT` | LFM3 | 11434 | The port ollama runs on |
| `MODEL` | LFM3 | lfm3:1.7b | Model from https://ollama.com/library |
| `OLLAMA_NUM_PARALLEL` | LFM3 | 5 | Amount of requests handled in parallel |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "ollama serve & pid=$!; sleep 5; ollama pull $MODEL; echo FROM $MODEL > /tmp/Modelfile; echo PARAMETER num_thread 8 >> /tmp/Modelfile; ollama create $MODEL -f /tmp/Modelfile; wait $pid"`
- **Volume:** `/root/.ollama`

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/lfm3)
