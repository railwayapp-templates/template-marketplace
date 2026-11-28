# Deploy DeepWiki Open AI Wiki for Your Repos on Railway

Turn any GitHub, GitLab or Bitbucket repo into an AI wiki with Q&A.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deepwiki-open-ai-wiki-for-your-repos)

## About

DeepWiki-Open is an open-source (MIT) tool that reads a GitHub, GitLab or Bitbucket repository and writes an interactive wiki about it: architecture pages, Mermaid diagrams and a chat that answers questions from the code. This community template runs it on one password-protected HTTPS URL with persistent storage.

DeepWiki-Open has a Next.js web interface and a Python (FastAPI) backend. The backend clones the repository you enter, splits and embeds its files, keeps the embeddings and generated wikis on disk, and calls your LLM provider for every page and answer. Upstream ships both parts in one container without a login and expects the browser to reach a second port. This template keeps the single container, adds a Caddy front door with HTTP basic auth and a generated password, serves the UI, API and WebSockets on one domain, stores clones, embeddings and wikis on a Railway volume, and pins upstream's image and source to one commit.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| DeepWiki | [baranberkay96/deepwiki-railway](https://github.com/baranberkay96/deepwiki-railway) (branch: main) (root: /services/deepwiki) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Public port (Caddy). Railway health-checks /health here; UI and API stay on localhost. |
| `OLLAMA_HOST` | - | Optional. URL of your own Ollama server (e.g. http://ollama.railway.internal:11434). |
| `DEEPWIKI_MODEL` | - | Optional default model id for that provider. Empty: gpt-6-luna / gemini-3.8-flash. |
| `GOOGLE_API_KEY` | (secret) | Optional. Gemini API key; used for generation and embeddings when OPENAI_API_KEY is none. |
| `OPENAI_API_KEY` | (secret) | Required. OpenAI key for wiki/chat generation and embeddings. Gemini only? Enter none. |
| `DEEPWIKI_PROVIDER` | auto | Provider preselected in the UI: auto (first key set), openai, google, openrouter, ollama. |
| `DEEPWIKI_AUTH_CODE` | - | Code for DEEPWIKI_AUTH_MODE (generated). Only used when that mode is true. |
| `DEEPWIKI_AUTH_MODE` | false | true = UI also asks DEEPWIKI_AUTH_CODE before generating/deleting. Not a login. |
| `OPENROUTER_API_KEY` | (secret) | Optional. Adds OpenRouter models to the UI (embeddings still need OpenAI or Gemini). |
| `BASIC_AUTH_PASSWORD` | (secret) | Login password (generated; read it here). Everything except /health requires it. |
| `BASIC_AUTH_USERNAME` | (secret) | Login name for the DeepWiki UI and API (letters, digits, . _ @ -). |
| `DEEPWIKI_CPU_THREADS` | - | Optional. FAISS/numpy threads; empty = from the service CPU limit, max 8. |
| `DEEPWIKI_EMBEDDER_TYPE` | - | Embeddings: empty = auto (openai, google or ollama). Changing it needs a re-index. |
| `DEEPWIKI_MAX_CONCURRENT_WIKI_TASKS` | - | Optional. Wikis generated at the same time; empty = half the CPU limit (min 1). |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.adalflow`

**Category:** AI/ML · **Tags:** deepwiki, documentation, wiki, rag, code-understanding · **Languages:** Python, Shell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/deepwiki-open-ai-wiki-for-your-repos)
