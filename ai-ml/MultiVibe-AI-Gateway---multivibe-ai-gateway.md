# Deploy MultiVibe AI Gateway on Railway

OpenAI-compatible gateway pooling many AI provider accounts behind one key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/multivibe-ai-gateway)

## About

[MultiVibe](https://github.com/thibautrey/multivibe) is a self-hosted, OpenAI-compatible AI gateway. Connect many provider accounts (OpenAI-compatible APIs, Mistral, Z.ai, xAI, OpenRouter, NVIDIA NIM, Ollama and more), then point any client at one `/v1` endpoint with one API key. It routes, falls back between accounts, supports model aliases, and ships a web dashboard for accounts, models, traces and usage.

This template builds MultiVibe **Core** from source (the repository's root `Dockerfile`: a Node control plane plus the Rust v1 edge) and runs it as a single service:
- the Rust edge serves the dashboard and the OpenAI-compatible API on the public domain (port 1455); the control plane stays on loopback
- a persistent volume at `/data` keeps accounts, OAuth state, aliases, jobs and traces across redeploys
- `ADMIN_TOKEN` and `PROXY_API_KEY` are generated for every deployment
- trace bodies and headers are not stored by default (`TRACE_INCLUDE_BODY=false`, `TRACE_INCLUDE_HEADERS=false`)
- the bundled Security module (reversible pseudonymization of secrets before prompts leave MultiVibe) is fetched at startup, because Railway does not check out git submodules

The first build takes a few minutes.

**After deploy:**
1. Open the service domain and sign in to the dashboard with the `ADMIN_TOKEN` value from the service's Variables.
2. Add your provider accounts under Accounts.
3. Optionally enable the Security module under Modules.
4. Point clients at `https://YOUR-RAILWAY-DOMAIN/v1` with `PROXY_API_KEY` as the Bearer key. Requests without the key get 401.

Only connect provider accounts you are entitled to use this way, and check each provider's terms: some consumer subscriptions do not allow use through a third-party gateway.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| multivibe | [thibautrey/multivibe](https://github.com/thibautrey/multivibe) (branch: main) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 1455 | Public port (the Rust edge). |
| `GIT_SHA` | railway | Build label shown in /health. |
| `BUILD_ID` | railway | Build label shown in /health. |
| `STORE_PATH` | /data/accounts.json | Provider accounts store (on the volume). |
| `ADMIN_TOKEN` | (secret) | Dashboard/admin login token. Generated per deployment. |
| `JOBS_DB_PATH` | /data/jobs.sqlite | Jobs database. |
| `MODULES_PATH` | /data/modules | Installed modules. |
| `V1_EDGE_PORT` | 1455 | Port the Rust edge listens on. |
| `PROXY_API_KEY` | (secret) | API key clients send as Bearer to /v1. Generated per deployment. |
| `PUBLIC_BASE_URL` | - | Public origin of the gateway. |
| `TRACE_FILE_PATH` | /data/requests-trace.jsonl | Request trace journal. |
| `OAUTH_STATE_PATH` | /data/oauth-state.json | OAuth state. |
| `V1_EDGE_JOBS_PATH` | /data/v1-edge-jobs.json | Edge jobs state. |
| `TRACE_INCLUDE_BODY` | false | Do not store prompt bodies in traces. |
| `CODEX_PROJECTS_PATH` | /data/codex-projects.json | Codex project registry. |
| `TRACE_INCLUDE_HEADERS` | false | Do not store request headers in traces. |
| `V1_EDGE_MODELS_CACHE_PATH` | /data/v1-edge-models-cache.json | Cached provider model lists. |
| `V1_EDGE_UPSTREAM_TIMEOUT_MS` | 600000 | Upstream inference timeout (10 min) so slow models are not cut off. |

## Configuration

- **Start command:** `/bin/sh -c "if [ ! -f /app/modules/security/multivibe.module.json ]; then mkdir -p /app/modules/security && node -e 'fetch(process.argv[1]).then(r=>{if(!r.ok)throw new Error(String(r.status));return r.arrayBuffer()}).then(b=>process.stdout.write(Buffer.from(b)))' https://codeload.github.com/thibautrey/multivibe-security-module/tar.gz/refs/heads/main | tar xz --strip-components=1 -C /app/modules/security && echo 'security module fetched' || echo 'security module download failed' >&2; fi; exec /usr/local/bin/start-multivibe.sh"`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** TypeScript, Swift, Rust, JavaScript, HTML, Python, Go, CSS, Shell, PowerShell, C, Objective-C++, Dockerfile, Inno Setup, Objective-C, CMake, Ruby, C++

[View on Railway →](https://railway.com/deploy/multivibe-ai-gateway)
