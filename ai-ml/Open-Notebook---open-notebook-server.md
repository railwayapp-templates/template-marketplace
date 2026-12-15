# Deploy Open Notebook on Railway

Open-source NotebookLM alternative: chat with PDFs, web pages and videos

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-notebook-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-notebook-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=open-notebook)

[Open Notebook](https://github.com/lfnovo/open-notebook) is an open-source alternative to Google's NotebookLM: collect sources in notebooks (PDFs, Office files, web pages, YouTube videos, audio, plain text), chat with them with citations, search them by meaning, write notes, run transformations such as summaries, and turn a notebook into a multi-speaker podcast. You bring your own AI provider: OpenAI, Anthropic, Google Gemini, OpenRouter, Groq, Mistral, DeepSeek, Ollama or any OpenAI-compatible server. This template runs the official image, pinned to a release, on its own SurrealDB database, with the password and the encryption key generated at deploy.

- **Locked from the first second.** Open Notebook has one shared password for the web app and its REST API; without it, anyone who finds the address can read your notebooks and spend your AI credits. The template generates `OPEN_NOTEBOOK_PASSWORD` and refuses to start with an empty or short one.
- **Your provider keys encrypted.** Keys you save in the app are encrypted in the database with `OPEN_NOTEBOOK_ENCRYPTION_KEY`, also generated at deploy (upstream's example compose file ships a public placeholder).
- **Two services.** Open Notebook (the web app, the API and the background worker that processes sources and podcasts) and SurrealDB, which holds notebooks, sources, notes, embeddings and settings. SurrealDB is reachable only over Railway's private network, with a generated root password. Uploaded files, generated podcasts and chat history sit on the app's volume, the database on its own. Upstream's background worker doesn't reconnect when SurrealDB restarts, so new sources would stay queued; the template restarts the worker as soon as the database is back.
- **One address.** The browser reaches the API through the web app's own `/api` path, so only one public domain is needed and a custom domain works without changing any variable.
- **A clear page instead of a crash loop.** If the password or key is missing, the database address is wrong, SurrealDB refuses the password or doesn't answer, or the service has too little memory, the domain shows a page that says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SurrealDB | `surrealdb/surrealdb:v2.7.0` | Database |
| Open Notebook | [two-workspaces/open-notebook](https://github.com/two-workspaces/open-notebook) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | SurrealDB | 8000 | SurrealDB's port on the private network (and its /health check). |
| `SURREAL_LOG` | SurrealDB | info | Log level. |
| `SURREAL_BIND` | SurrealDB | [::]:8000 | Listens on the private network only (the service has no public domain). |
| `SURREAL_PASS` | SurrealDB | - | Root password, generated at deploy. SurrealDB keeps the first one: changing this later doesn't change it in the database. |
| `SURREAL_PATH` | SurrealDB | rocksdb:/data/open-notebook.db | RocksDB files on the volume. |
| `SURREAL_USER` | SurrealDB | (secret) | Root user, created on the first start. |
| `SURREAL_NO_BANNER` | SurrealDB | true | No ASCII banner in the logs. |
| `SURREAL_ROCKSDB_BLOCK_CACHE_SIZE` | SurrealDB | 67108864 | RocksDB read cache in bytes (64 MB). The default is sized from the host's memory, not this service's limit. |
| `PORT` | Open Notebook | 8502 | Port of the web app (it forwards /api/* to the API inside the container); leave it at 8502. |
| `SURREAL_URL` | Open Notebook | - | SurrealDB over Railway's private network; leave as is. |
| `CORS_ORIGINS` | Open Notebook | - | Other sites allowed to call the API from a browser. The app itself calls it on its own address, so this doesn't need changing for a custom domain. |
| `SURREAL_USER` | Open Notebook | (secret) | Database user, wired to the SurrealDB service; leave as is. |
| `GOOGLE_API_KEY` | Open Notebook | (secret) | Optional. A Google Gemini key (or add it later in the app). |
| `OPENAI_API_KEY` | Open Notebook | (secret) | Optional. An OpenAI key; you can also add keys for any provider later in the app under Manage > Models. |
| `SURREAL_DATABASE` | Open Notebook | open_notebook | SurrealDB database. |
| `SURREAL_PASSWORD` | Open Notebook | (secret) | Database password, wired to the SurrealDB service; leave as is. |
| `ANTHROPIC_API_KEY` | Open Notebook | (secret) | Optional. An Anthropic key (or add it later in the app). |
| `SURREAL_NAMESPACE` | Open Notebook | open_notebook | SurrealDB namespace. |
| `OPENROUTER_API_KEY` | Open Notebook | (secret) | Optional. An OpenRouter key (or add it later in the app). |
| `OPEN_NOTEBOOK_PASSWORD` | Open Notebook | (secret) | Password for the web app and the REST API (send it as Authorization: Bearer <password>). Generated at deploy; 12+ characters, required. |
| `OPEN_NOTEBOOK_ENCRYPTION_KEY` | Open Notebook | - | Encrypts the AI provider keys you save under Manage > Models. Generated at deploy; keep it once keys are saved. |

## Configuration

- **Start command:** `/surreal start`
- **Healthcheck:** `/health`
- **Volume:** `/data`
- **Healthcheck:** `/api/auth/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/open-notebook-server)
