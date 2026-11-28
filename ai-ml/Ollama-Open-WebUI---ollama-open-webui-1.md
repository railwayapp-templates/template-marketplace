# Deploy Ollama + Open WebUI on Railway

Private ChatGPT-style AI: Ollama models + Open WebUI, no API keys

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ollama-open-webui-1)

## About

Ollama runs open large language models such as Llama, Qwen, Gemma and Mistral on your own server. Open WebUI is a ChatGPT-style interface for them, with chat history, document chat (RAG), multiple users and roles. Together they give you a private AI chat with no API keys and no data sent to a third party.

Ollama downloads models to disk and loads them into memory to answer requests; it has no login of its own, so it must stay private. Open WebUI stores users and chats in a database and needs a fixed secret key and an admin account that only you control: on a fresh install, the first person to sign up becomes the admin. On shared cloud CPUs, Ollama also needs its thread count set to the service's vCPU limit, or it starts one thread per host core and answers very slowly.

This template runs Ollama privately with a starter model downloaded at deploy, Open WebUI with the admin account created for you and public sign-up off, and PostgreSQL for users and chats, all on Railway's private network with pinned, tested versions.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ollama | `ollama/ollama:0.40.18` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Open WebUI | `ghcr.io/open-webui/open-webui:v0.13.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Ollama | 11434 | Port Ollama listens on (used by the healthcheck) |
| `OLLAMA_HOST` | Ollama | :: | Listen on the private network (IPv6) on port 11434 |
| `OLLAMA_SETUP_SH` | Ollama | #!/bin/sh
# Pulls the starter model on first start; skipped when it is already on the volume.
model="$OLLAMA_DEFAULT_MODEL"
[ -z "$model" ] && { echo "model-setup: OLLAMA_DEFAULT_MODEL empty, skipped"; exit 0; }
i=0
until ollama list >/dev/null 2>&1; do
  i=$((i+1)); [ "$i" -gt 180 ] && { echo "model-setup: Ollama did not start"; exit 1; }; sleep 1
done
if ollama show "$model" >/dev/null 2>&1; then echo "model-setup: $model already present, skipped"; exit 0; fi
echo "model-setup: pulling $model"
for n in 1 2 3; do
  if ollama pull "$model" >/tmp/model-pull.log 2>&1; then echo "model-setup: $model ready"; exit 0; fi
  echo "model-setup: pull failed (try $n): $(tail -c 300 /tmp/model-pull.log | tr '\r' '\n' | tail -n 1)"; sleep 15
done
exit 1
 | First-start script run by the start command: pulls OLLAMA_DEFAULT_MODEL if it is not on the volume yet |
| `LLAMA_ARG_THREADS` | Ollama | 8 | CPU threads per model. Match your plan's vCPU limit (Hobby 8). Without it Ollama starts one thread per host core and replies become very slow |
| `OLLAMA_KEEP_ALIVE` | Ollama | 10m | How long a model stays in memory after the last request. Longer means faster replies but more RAM held |
| `LLAMA_ARG_CACHE_RAM` | Ollama | 1024 | Max RAM in MiB for the prompt cache (default would be 8 GiB, more than the Hobby memory limit) |
| `OLLAMA_DEFAULT_MODEL` | Ollama | llama3.2:3b | Model pulled on first start (any tag from ollama.com/library; llama3.2:3b is 2 GB). Pull more in Open WebUI under Admin Panel > Settings > Models. Hobby volumes hold 5 GB |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |
| `PORT` | Open WebUI | 8080 | Port Open WebUI listens on |
| `DATA_DIR` | Open WebUI | /app/backend/data | Uploaded files, document index and cache, on the volume |
| `WEBUI_URL` | Open WebUI | - | Public URL of this service (auto-configured) |
| `DATABASE_URL` | Open WebUI | - | Postgres over the private network (auto-configured) |
| `DO_NOT_TRACK` | Open WebUI | true | Turn off usage analytics |
| `DEFAULT_MODELS` | Open WebUI | - | Model selected for new chats (the starter model) |
| `OLLAMA_BASE_URL` | Open WebUI | - | Ollama over the private network (auto-configured) |
| `WEBUI_ADMIN_NAME` | Open WebUI | Admin | Admin display name |
| `WEBUI_SECRET_KEY` | Open WebUI | (secret) | Signs logins (generated). Without it, Open WebUI makes a new key on every redeploy and logs everyone out |
| `ENABLE_OLLAMA_API` | Open WebUI | true | Use the Ollama service in this project |
| `ENABLE_OPENAI_API` | Open WebUI | false | OpenAI-compatible connections. Off by default; add one in Admin Panel > Settings > Connections to use cloud models next to Ollama |
| `WEBUI_ADMIN_EMAIL` | Open WebUI | admin@example.com | Email of the admin account, created on first start. You log in with it; change it to your own before deploying |
| `SCARF_NO_ANALYTICS` | Open WebUI | true | Turn off usage analytics |
| `ANONYMIZED_TELEMETRY` | Open WebUI | false | Turn off anonymous telemetry of the vector store |
| `WEBUI_ADMIN_PASSWORD` | Open WebUI | (secret) | Admin password (generated). Read it here after deploy |
| `AIOHTTP_CLIENT_TIMEOUT` | Open WebUI | 900 | Seconds to wait for a model reply. CPU models can be slow on long answers |

## Configuration

- **Start command:** `/bin/sh -c "printenv OLLAMA_SETUP_SH > /tmp/model-setup.sh; sh /tmp/model-setup.sh & exec ollama serve"`
- **Healthcheck:** `/`
- **Volume:** `/root/.ollama`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/backend/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/ollama-open-webui-1)
