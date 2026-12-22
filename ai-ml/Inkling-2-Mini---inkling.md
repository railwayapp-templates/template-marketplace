# Deploy Inkling 2 Mini on Railway

Self-host Thinking Machines' Inkling 2 Mini with Ollama and a chat UI.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/inkling)

## About

![Inkling 2 Mini](https://github.com/thinking-machines-lab.png)

Inkling 2 Mini is the open-weights model from **Thinking Machines Lab**, released on November 20, 2026 under the **Apache 2.0** license. It has 26.4B parameters but only about 5.4B active per token, thanks to a sparse Mixture-of-Experts design with looped layers. That makes it one of the strongest models you can run without a GPU. It reads text and images, supports tool calling and a thinking mode, and has been pulled about 598,000 times from the Ollama library in its first month. This template runs it on your own Railway project with **Ollama** as the model server and **Open WebUI** as a ChatGPT-style chat screen. The model downloads itself on first start. No API keys, no per-token fees, and no prompts sent to a third party. Compare a hosted chat subscription at about $20/month per seat (approximate).

---

**Strong model, small footprint.** On Artificial Analysis' Intelligence Index, Inkling 2 Mini scores about 20, level with Qwen3.8 27B, while using a fraction of the compute per token. Its looped layers run the middle of the network three times, which adds reasoning depth without adding weights.

**Runs on CPU.** Railway has no GPUs, so this template runs the model on CPU. Because only about 5B parameters are active per token, it stays usable: expect a steady stream of text rather than instant answers. It suits private chat, drafting, summaries and agent experiments far better than high-traffic production APIs.

**Vision and tools.** Paste a screenshot, chart or photo into Open WebUI and ask about it. Tool calling works through Ollama's API, so agents and coding assistants can use the model as a private backend.

**Your data stays yours.** Prompts, files and history are stored on volumes in your Railway project. Nothing is sent to Thinking Machines or any other provider.

**Pay only while it works.** Railway bills memory that is actually used. The model unloads after 30 idle minutes (`OLLAMA_KEEP_ALIVE`), so a quiet instance costs little more than its storage.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ollama | `ollama/ollama` | Database |
| Open WebUI | `ghcr.io/open-webui/open-webui:main` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `OLLAMA_HOST` | Ollama | :: | Address Ollama listens on. :: means all interfaces, so Open WebUI can reach it over Railway's private network. |
| `OLLAMA_MODEL` | Ollama | inkling-2-mini | Model downloaded automatically on first start. inkling-2-mini is about 20 GB and needs roughly 24 GB of RAM. |
| `OLLAMA_ORIGINS` | Ollama | - | Origins allowed to call the Ollama API. Limited to the private network by default. |
| `OLLAMA_KEEP_ALIVE` | Ollama | 30m | How long the model stays loaded in memory after the last request before it is unloaded. |
| `OLLAMA_NUM_PARALLEL` | Ollama | 1 | Requests processed at the same time per model. 1 keeps memory use predictable on CPU. |
| `OLLAMA_CONTEXT_LENGTH` | Ollama | 8192 | Context window in tokens. Kept at 8192 to limit RAM; raise it only if your plan has spare memory. |
| `OLLAMA_MAX_LOADED_MODELS` | Ollama | 1 | Maximum models held in memory at once. Keep at 1 so a second model cannot exhaust RAM. |
| `DEFAULT_MODELS` | Open WebUI | - | Model selected by default in new chats. Follows the Ollama service's OLLAMA_MODEL. |
| `OLLAMA_BASE_URL` | Open WebUI | - | Private URL of the Ollama service that Open WebUI sends chats to. |
| `WEBUI_SECRET_KEY` | Open WebUI | (secret) | Secret used to sign Open WebUI login sessions. Generated automatically; keep it stable. |

## Configuration

- **Start command:** `/bin/sh -c "ollama serve & until ollama list >/dev/null 2>&1; do sleep 1; done; ollama pull ${OLLAMA_MODEL:-inkling-2-mini}; wait"`
- **Volume:** `/root/.ollama`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/backend/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/inkling)
