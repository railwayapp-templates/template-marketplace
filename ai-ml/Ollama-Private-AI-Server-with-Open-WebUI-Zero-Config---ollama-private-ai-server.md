# Deploy Ollama Private AI Server with Open WebUI, Zero Config on Railway

Run open LLMs on a private Ollama server with a web chat UI.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ollama-private-ai-server)

## About

![Ollama logo](https://github.com/ollama.png)

Ollama is the most popular way to **run open-weight large language models on your own server**. It downloads models such as Llama, Gemma, Qwen, Mistral, Phi and DeepSeek and serves them through a simple HTTP API that many apps and libraries already support. This template pairs a private Ollama server with Open WebUI, a ChatGPT-style chat interface, and pins both images to tested versions: Ollama 0.40.16 and Open WebUI v0.13.3. There is nothing to fill in at deploy time: secrets are generated, the services are wired together over Railway's private network, and you pull models from the browser. Ollama is MIT licensed with about 187,500 GitHub stars; Open WebUI has about 159,000 stars under its own Open WebUI License. Railway servers have no GPU, so models run on the CPU and small models work best. ChatGPT Plus costs $20 per person per month. This template costs about $10–40/month on Railway, mostly driven by the memory your models need.

---

Every prompt sent to a public AI service leaves your control. Running Ollama yourself keeps conversations, documents and model choice inside your own Railway project, with one flat infrastructure bill instead of a subscription per person.

**Pinned, predictable versions.** Both images use fixed version tags, so redeploys never pull a surprise upgrade. You choose when to move to a newer release.

**Pull models from the browser.** Open WebUI's admin settings can download any model from the Ollama library by name, with no shell access needed.

**One model at a time by default.** `OLLAMA_MAX_LOADED_MODELS` is `1` and `OLLAMA_NUM_PARALLEL` is `1`, which keeps memory use predictable on CPU-only servers.

**Frees memory when idle.** `OLLAMA_KEEP_ALIVE` unloads a model after five idle minutes, so an unused server stays light.

**Patient with slow answers.** `AIOHTTP_CLIENT_TIMEOUT` is 600 seconds, so long CPU generations finish instead of timing out.

**Private network by design.** Ollama listens on `[::]:11434`, the IPv6 address Railway's private network uses, and has no public domain.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| open-webui | `ghcr.io/open-webui/open-webui:v0.13.3` | Web service |
| ollama | `ollama/ollama:0.40.16` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATA_DIR` | open-webui | /data | Folder on the volume for users, chats and uploads |
| `OLLAMA_BASE_URL` | open-webui | http://ollama.railway.internal:11434 | Private URL of the Ollama service |
| `WEBUI_SECRET_KEY` | open-webui | (secret) | Auto-generated key that signs login sessions |
| `AIOHTTP_CLIENT_TIMEOUT` | open-webui | 600 | Seconds to wait for slow model replies |
| `PORT` | ollama | 11434 | Port the Ollama API listens on |
| `OLLAMA_HOST` | ollama | [::]:11434 | Bind address; [::] serves the private network |
| `OLLAMA_KEEP_ALIVE` | ollama | 5m | How long an idle model stays loaded in memory |
| `OLLAMA_NUM_PARALLEL` | ollama | 1 | Requests each loaded model handles at once |
| `OLLAMA_MAX_LOADED_MODELS` | ollama | 1 | Models kept in memory at the same time |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Healthcheck:** `/`
- **Volume:** `/root/.ollama`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/ollama-private-ai-server)
