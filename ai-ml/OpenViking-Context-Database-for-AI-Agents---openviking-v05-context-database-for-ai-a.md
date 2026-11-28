# Deploy OpenViking Context Database for AI Agents on Railway

One self-hosted store for agent memory, knowledge and skills, with an API.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openviking-v05-context-database-for-ai-a)

## About

OpenViking, an open-source project from Volcengine (AGPL-3.0), is a context database for AI agents. It keeps an agent's memory, its knowledge base and its skills in one workspace and serves them through a REST API, an MCP endpoint and the Studio web console. This template runs OpenViking v0.5.1 with persistent storage and authentication on.

OpenViking stores context like a file system (`viking://resources`, `viking://~/memories`, `viking://~/skills`). Every added file or conversation is summarized into short abstracts and overviews by an LLM and indexed with embeddings, so agents can load only the level of detail they need. Self-hosting it means running the Python server with its embedded file store and vector index on a persistent disk, configuring an embedding model and an LLM, and protecting the API with keys. This community template uses the official v0.5.1 image, keeps all data on a Railway volume, turns on API-key authentication with a generated root key, and enables OAuth so web MCP clients can connect over HTTPS.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenViking | `ghcr.io/volcengine/openviking:v0.5.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 1933 | Port the server listens on; Railway routes the domain and the healthcheck here. |
| `OV_LOG_LEVEL` | INFO | Server log level: DEBUG, INFO, WARNING, ERROR. |
| `OV_VLM_MODEL` | gpt-5.4 | LLM model id (upstream's OpenAI preset). A smaller model lowers ingestion cost. |
| `OPENAI_API_KEY` | (secret) | REQUIRED. API key for an OpenAI-compatible endpoint, used for embeddings and the LLM by default. |
| `OV_VLM_API_KEY` | (secret) | LLM key. Defaults to OPENAI_API_KEY; override to use a different provider. |
| `OPENAI_API_BASE` | https://api.openai.com/v1 | OpenAI-compatible base URL shared by embeddings and LLM (e.g. https://openrouter.ai/api/v1). |
| `OV_VLM_API_BASE` | - | LLM base URL. Defaults to OPENAI_API_BASE. |
| `OV_VLM_PROVIDER` | openai | LLM provider for summaries and memory extraction: openai, volcengine, litellm, kimi, glm, ... |
| `OV_OAUTH_ENABLED` | true | OAuth 2.1 for MCP clients such as Claude.ai and ChatGPT; consent still needs a user API key. |
| `OV_EMBEDDING_MODEL` | text-embedding-3-small | Embedding model id. Fix it before adding data: a new model needs a reindex. |
| `OPENVIKING_WITH_BOT` | 1 | 1 runs the built-in VikingBot (Studio chat) next to the API, shell exec off; 0 runs the API only. |
| `OPENVIKING_CONF_MODE` | seed | seed writes ov.conf only on a new volume; overwrite rewrites it from OPENVIKING_CONF_CONTENT each start. |
| `OV_EMBEDDING_API_KEY` | (secret) | Embedding key. Defaults to OPENAI_API_KEY. |
| `OV_EMBEDDING_API_BASE` | - | Embedding base URL. Defaults to OPENAI_API_BASE. |
| `OV_EMBEDDING_PROVIDER` | openai | Embedding provider: openai, azure, volcengine, jina, voyage, gemini, dashscope, cohere, ... |
| `OV_EMBEDDING_DIMENSION` | 1536 | Vector size of the embedding model (1536 for text-embedding-3-small). Must match the model. |
| `OPENVIKING_CONF_CONTENT` | {
  "storage": {
    "workspace": "/app/.openviking/data",
    "agfs": {
      "backend": "local",
      "timeout": 10
    },
    "vectordb": {
      "name": "context",
      "backend": "local",
      "project": "default"
    }
  },
  "log": {
    "level": "${OV_LOG_LEVEL}",
    "output": "stdout"
  },
  "server": {
    "host": "0.0.0.0",
    "port": 1933,
    "workers": 1,
    "auth_mode": "api_key",
    "root_api_key": "${OPENVIKING_ROOT_API_KEY}",
    "cors_origins": [
      "*"
    ]
  },
  "oauth": {
    "enabled": "${OV_OAUTH_ENABLED}"
  },
  "embedding": {
    "dense": {
      "provider": "${OV_EMBEDDING_PROVIDER}",
      "api_base": "${OV_EMBEDDING_API_BASE}",
      "api_key": "${OV_EMBEDDING_API_KEY}",
      "model": "${OV_EMBEDDING_MODEL}",
      "dimension": "${OV_EMBEDDING_DIMENSION}"
    }
  },
  "vlm": {
    "provider": "${OV_VLM_PROVIDER}",
    "api_base": "${OV_VLM_API_BASE}",
    "api_key": "${OV_VLM_API_KEY}",
    "model": "${OV_VLM_MODEL}"
  },
  "bot": {
    "sandbox": {
      "backend": "direct",
      "backends": {
        "direct": {
          "allow_exec": false
        }
      }
    }
  }
} | Seed ov.conf. ${VAR} placeholders are filled from this service's variables at every start. |
| `OPENVIKING_ROOT_API_KEY` | (secret) | Root (admin) key, generated at deploy. Creates accounts and user keys; it cannot read tenant data. |
| `OPENVIKING_PUBLIC_BASE_URL` | - | Public HTTPS URL used for OAuth metadata and MCP upload/download links. |

## Configuration

- **Start command:** `/bin/sh -c 'set -eu; conf="${OPENVIKING_CONFIG_FILE:-/app/.openviking/ov.conf}"; mode="${OPENVIKING_CONF_MODE:-seed}"; mkdir -p "$(dirname "$conf")"; case "$mode" in seed) if [ -s "$conf" ]; then write=0; else write=1; fi;; overwrite) write=1; if [ -s "$conf" ]; then cp -p "$conf" "$conf.previous"; fi;; *) echo "[railway] OPENVIKING_CONF_MODE must be seed or overwrite, got: $mode" >&2; exit 2;; esac; if [ "$write" = 1 ]; then if [ -z "${OPENVIKING_CONF_CONTENT:-}" ]; then echo "[railway] OPENVIKING_CONF_CONTENT is empty, cannot create $conf" >&2; exit 2; fi; (umask 077; printf "%s\n" "$OPENVIKING_CONF_CONTENT" > "$conf.tmp"); mv -f "$conf.tmp" "$conf"; echo "[railway] wrote $conf from OPENVIKING_CONF_CONTENT ($mode mode)"; else echo "[railway] keeping existing $conf (seed mode: OPENVIKING_CONF_CONTENT only seeds a new volume)"; fi; set -- --host 0.0.0.0 --port "${PORT:-1933}"; case "${OPENVIKING_WITH_BOT:-1}" in 1|true|TRUE|yes|on) set -- "$@" --with-bot --disable-bot-logging;; 0|false|FALSE|no|off) ;; *) echo "[railway] OPENVIKING_WITH_BOT must be 1 or 0" >&2; exit 2;; esac; echo "[railway] starting openviking-server $*"; exec openviking-server "$@"'`
- **Healthcheck:** `/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/.openviking`

**Category:** AI/ML · **Tags:** openviking, context-database, memory, rag, ai-agents

[View on Railway →](https://railway.com/deploy/openviking-v05-context-database-for-ai-a)
