# Deploy Agent Zero · Quick Start on Railway

Open-source AI agent with its own Linux shell, memory and a secured web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agent-zero-quick-start)

## About

Agent Zero is an open-source, general-purpose AI agent. Instead of a fixed set of tools, it gets its own Linux environment: it writes and runs code, uses the terminal, searches and browses the web, keeps long-term memory, learns from documents you give it, and hands subtasks to subordinate agents. You work with it in a chat-style web UI or call it over HTTP, and it can connect to MCP servers and run scheduled tasks.

This template deploys the latest official `agent0ai/agent-zero` image as one service with a volume. The agent can run shell commands as root inside its container, so the template locks the UI down before the first request:

- **Login from the first request.** `AUTH_LOGIN` and `AUTH_PASSWORD` are generated for each deploy. Without them, the UI and its API redirect to the login page. There is no default account.
- **Your data on a volume.** Everything Agent Zero keeps in `/a0/usr` (settings, saved API keys, memory, knowledge, chats, projects, the agent's work folder, uploads, skills and scheduled tasks) lives on a Railway volume and survives redeploys and upgrades.
- **Memory works on Railway.** The current image ships a broken numpy install (numpy 1.26.4 laid over leftovers of numpy 2.3.5), so the embedding model behind memory and knowledge fails to load with `All ufuncs must have type numpy.ufunc`. The start command removes the leftover files before Agent Zero starts. It only acts while that import is broken, so it does nothing once upstream fixes the image.
- **One public port.** Only the web UI gets a domain. The SSH server, the built-in SearXNG search engine and the tunnel API inside the container stay private.
- **Healthcheck.** Railway waits for `/api/health` before routing traffic to a new deployment.
- **No key needed to boot.** The LLM provider keys are optional. The UI, login, settings, knowledge import and memory all work before you add one.

### Getting started

1. Deploy. Optionally paste an OpenRouter, OpenAI or Anthropic API key into the matching variable first; you can also add keys later.
2. Wait for the agent-zero service to turn green. The image is large, so the first deploy takes a few minutes.
3. Open the service's **Variables** tab and copy `AUTH_LOGIN` and `AUTH_PASSWORD`.
4. Open the public URL and sign in.
5. Open **Settings**. Agent Zero's default model preset uses OpenRouter, so with `API_KEY_OPENROUTER` set you can start chatting right away. With an OpenAI or Anthropic key, choose a model from that provider for the chat and utility models. You can also paste keys into Settings instead of using variables.
6. Ask it for something real, such as "clone this repository and summarise how it handles auth" or "find this week's releases of my three favourite libraries and write a changelog to a file".
7. To give it reference material, use **Import knowledge** in the chat input. Files are stored on the volume and indexed into memory.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agent-zero | `agent0ai/agent-zero:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 80 | Port the Agent Zero web UI listens on. The image hard-codes 80; the domain and healthcheck use this value |
| `AUTH_LOGIN` | (secret) | Generated web UI user name. Login is required while this is set; do not empty it |
| `AUTH_PASSWORD` | (secret) | Generated web UI password. Copy it from here after deploying |
| `API_KEY_OPENAI` | (secret) | Optional. OpenAI API key. Pick an OpenAI model under Settings after deploying |
| `API_KEY_ANTHROPIC` | (secret) | Optional. Anthropic API key. Pick an Anthropic model under Settings after deploying |
| `API_KEY_OPENROUTER` | (secret) | Optional. OpenRouter API key. Agent Zero's default model preset uses OpenRouter, so this key makes chat work with no further setup |

## Configuration

- **Start command:** `/bin/sh -c 'P=/opt/venv-a0/bin/python; if ! $P -c "import scipy.special" 2>/dev/null; then echo "[railway-start] scipy.special fails to import (numpy 2 files left over in the image), removing them"; $P -c "import csv,glob,os,shutil,numpy as n;sp=os.path.dirname(os.path.dirname(n.__file__));rec=lambda d:{r[0] for r in csv.reader(open(d+\"/RECORD\")) if r};keep=set().union(*map(rec,glob.glob(sp+\"/numpy-1.*.dist-info\")));old=glob.glob(sp+\"/numpy-2.*.dist-info\") if keep else [];bad=[os.path.join(sp,f) for d in old for f in rec(d)-keep if f.startswith(\"numpy/\")];[os.remove(f) for f in bad if os.path.isfile(f)];[shutil.rmtree(d) for d in old];print(\"[railway-start] removed\",len(bad),\"files\")"; $P -c "import scipy.special" && echo "[railway-start] scipy.special ok" || echo "[railway-start] scipy.special still fails, memory features may not work"; fi; exec /exe/initialize.sh "${BRANCH:-main}"'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/a0/usr`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agent-zero-quick-start)
