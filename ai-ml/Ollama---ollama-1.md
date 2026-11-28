# Deploy Ollama on Railway

Ollama with Open WebUI chat, the public API behind a key, models on volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ollama-1)

## About

[Ollama](https://github.com/ollama/ollama) runs open language models (Qwen, Llama, Gemma, DeepSeek, Mistral and hundreds more from its library) behind an HTTP API, plus an OpenAI-compatible endpoint at `/v1`. This template runs it together with [Open WebUI](https://github.com/open-webui/open-webui), so right after the deploy you can chat with your models in the browser, and other tools can use the API with a key.

There are two services. Ollama is the official image (pinned to 0.40.17) with Caddy in front and your models on a volume. Open WebUI (v0.13.4) is the chat page, with its accounts and chats on a second volume.

Sign in at `OPEN_WEBUI_URL` with the email you enter at deploy (`WEBUI_ADMIN_EMAIL`) and the generated `WEBUI_ADMIN_PASSWORD`. Open WebUI normally makes whoever signs up first the admin, which is a race on a public URL; here the admin exists before the URL goes live, and sign-up is off. Add people under Admin Settings, Users.

Ollama has no authentication. A public Ollama lets anyone who finds the address run your models, pull new ones onto your volume or delete them, all on your bill. So the public domain only reaches Caddy, which lets a request through when it carries `Authorization: Bearer ` (generated at deploy). Ollama's own port, 11434, is reachable only on the project's private network, and that's how Open WebUI talks to it.

The model in `OLLAMA_PULL_MODELS` (`qwen3:1.7b` by default, 1.4 GB) is pulled on the first start and kept on the volume. Pull more from Open WebUI's model settings or add them to the variable. Models load on the first request and unload after `OLLAMA_KEEP_ALIVE` (30 minutes) without requests, so an idle service doesn't hold gigabytes of RAM. The tradeoff is the reload: reading `qwen3:1.7b` from the volume and preparing it for the CPU took 20 seconds in my tests, so the first message after a quiet half hour waits that long. Railway has no GPUs, so everything runs on the CPU, and bigger models are slower. On Hobby the volume holds 5 GB, enough for a few small models or one around 4 GB, such as `gemma3:4b`.

The problem that took longest to find: Railway's machines have 48 cores, and llama.cpp (which runs the models inside Ollama) started 48 threads, although a Hobby service gets 8 vCPUs. The threads fought over the CPU and a one-word answer took 180 seconds. The start script now reads the container's CPU limit and sets the thread count to match. With 8 threads `qwen3:1.7b` generated 71 to 91 tokens a second and read prompts at about 300 tokens a second, more than a hundred times faster than before.

Before publishing I tested it on Railway. Without the key, or with a wrong one, Ollama's API answered 401; with the key both `/api/generate` and `/v1/chat/completions` answered. In Open WebUI a sign-up attempt got 403, the admin signed in, `qwen3:1.7b` was listed and a chat answered in 3.5 seconds. Then I restarted both services at once: the model was still on the volume, the admin signed in and the saved chat was still there. Open WebUI used 1.1 to 1.7 GB of RAM, and Ollama 0.5 GB with no model loaded or 1.6 GB with `qwen3:1.7b` loaded, so expect roughly $16 to $33 a month at Railway's RAM price depending on how often the model is in memory. Pulling a second model from Open WebUI's admin settings worked too.

I also switched off three Open WebUI extras that call the model again after every message (autocomplete while typing, follow-up suggestions and tags). On a CPU each one queues behind your next question. Chat titles are still generated.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ollama | [dektionstudio/railway-template-images](https://github.com/dektionstudio/railway-template-images) (root: /ollama) | Web service |
| Open WebUI | `ghcr.io/open-webui/open-webui:v0.13.4` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Ollama | 8080 | Port Railway routes to (Caddy) |
| `OLLAMA_URL` | Ollama | - | Public API base URL (needs the key). OpenAI-compatible clients use OLLAMA_URL/v1 |
| `OLLAMA_API_KEY` | Ollama | (secret) | Send it as Authorization: Bearer <key> (generated) |
| `OLLAMA_KEEP_ALIVE` | Ollama | 30m | Unload a model after this much idle time, so RAM (and cost) drops when nobody uses it. Loading qwen3:1.7b again takes about 20 s |
| `OLLAMA_PULL_MODELS` | Ollama | qwen3:1.7b | Models pulled at start, comma-separated (ollama.com/library). qwen3:1.7b needs about 2 GB of RAM; the Hobby volume (5 GB) fits models up to about 4 GB, like gemma3:4b |
| `OLLAMA_NUM_PARALLEL` | Ollama | 1 | Requests served at once per model; each one needs its own context memory |
| `OLLAMA_CONTEXT_LENGTH` | Ollama | 4096 | Default context window in tokens; larger windows need more RAM |
| `OLLAMA_MAX_LOADED_MODELS` | Ollama | 1 | Models kept in memory at once |
| `PORT` | Open WebUI | 8080 | Port of the web app |
| `WEBUI_URL` | Open WebUI | - | Public URL; set your custom domain here if you add one |
| `ENABLE_SIGNUP` | Open WebUI | false | Closed; the admin adds users or opens sign-up in Admin Settings |
| `OPEN_WEBUI_URL` | Open WebUI | - | Open this and sign in with WEBUI_ADMIN_EMAIL and WEBUI_ADMIN_PASSWORD |
| `OLLAMA_BASE_URL` | Open WebUI | - | Ollama over the private network |
| `WEBUI_ADMIN_NAME` | Open WebUI | Admin | Display name of the admin |
| `WEBUI_SECRET_KEY` | Open WebUI | (secret) | Signs sessions (generated) |
| `ENABLE_OPENAI_API` | Open WebUI | false | No OpenAI-style connection until you add one in Admin Settings, Connections |
| `WEBUI_ADMIN_EMAIL` | Open WebUI | - | Email of the admin account, created on first start |
| `WEBUI_ADMIN_PASSWORD` | Open WebUI | (secret) | Password of the admin account (generated) |
| `ENABLE_TAGS_GENERATION` | Open WebUI | false | Off for the same reason |
| `ENABLE_FOLLOW_UP_GENERATION` | Open WebUI | false | Off for the same reason; chat titles are still generated |
| `ENABLE_AUTOCOMPLETE_GENERATION` | Open WebUI | false | Off: on a CPU every suggestion while typing is another model run |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.ollama`
- **Healthcheck:** `/health`
- **Volume:** `/app/backend/data`

**Category:** AI/ML · **Tags:** ollama, llm, local-llm, openai-compatible, qwen, llama · **Languages:** Shell, Dockerfile, JavaScript, TypeScript

[View on Railway →](https://railway.com/deploy/ollama-1)
