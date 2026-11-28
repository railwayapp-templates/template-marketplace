# Deploy AnythingLLM on Railway

Chat with your documents, run AI agents and share private workspaces.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/anythingllm-private-chatgpt)

## About

![AnythingLLM logo](https://raw.githubusercontent.com/Mintplex-Labs/anything-llm/master/frontend/public/favicon.png)

AnythingLLM is an open source AI workspace from Mintplex Labs that lets your team **chat with its own documents, run AI agents and share private workspaces** from one web app. It is MIT-licensed, has about 68,000 GitHub stars, and works with OpenAI, Anthropic, Gemini, Groq, OpenRouter, Ollama and many other model providers. Upload PDFs, Word files, spreadsheets or web pages, and it chunks, embeds and stores them in a built-in vector database so answers cite your sources. This template runs the Docker edition on Railway, the version with multi-user accounts, workspace permissions and embeddable chat widgets, on one service with a persistent volume. Hosted AnythingLLM Cloud starts at $50/month. Here the app costs about $5–10/month on Railway, plus whatever your model provider bills for tokens.

---

Most "chat with your PDFs" setups need several moving parts: a chat UI, an embedding model, a vector database, a document parser and something to manage users. AnythingLLM ships all of them in one container. The default embedder runs on CPU inside the app, LanceDB stores vectors on disk, and SQLite holds users, chats and settings.

**Bring your own model.** AnythingLLM does not include an LLM. You pick a provider during setup and paste its API key. Cloud models need no GPU, so a small Railway service is enough. To keep everything private, point it at an Ollama server you run yourself.

**Workspaces keep knowledge separate.** Each workspace has its own documents, system prompt, model settings and chat history. Sales can query the pricing sheets while engineering asks about the runbooks, without either seeing the other's files.

**Data connectors.** Besides file uploads, AnythingLLM can pull in website pages, GitHub and GitLab repositories, YouTube transcripts and Confluence spaces, then keep them as documents you can attach to any workspace.

**Lock it down on day one.** The app is open to anyone with the URL until you protect it. In the setup wizard choose a password for single-user use, or turn on multi-user mode and create an admin account. Multi-user mode cannot be switched back to single-user later.

**One instance, by design.** Because data sits in SQLite and LanceDB on one volume, AnythingLLM runs as a single replica. Scale it up with more RAM and CPU rather than more copies.

Typical cost: **~$5–10/month** on Railway for the app and volume at team scale, plus model usage. AnythingLLM Cloud is $50/month for Basic and $99/month for Pro.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| AnythingLLM | `mintplexlabs/anythingllm:railway` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3001 | Port Railway routes traffic to; matches SERVER_PORT (3001). |
| `SERVER_PORT` | 3001 | Port the AnythingLLM server and web UI listen on. |
| `STORAGE_DIR` | /storage | Folder for the SQLite database, vector store, uploads and settings; the volume mount. |

## Configuration

- **Volume:** `/storage`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/anythingllm-private-chatgpt)
