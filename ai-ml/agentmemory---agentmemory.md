# Deploy agentmemory on Railway

Agent memory server shared by Claude Code, Codex, Cursor and MCP clients

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agentmemory)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agentmemory?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=agentmemory)

[agentmemory](https://github.com/rohitg00/agentmemory) is an open-source memory server for AI coding agents. Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Hermes and any MCP client save what they learn while they work, and get the relevant pieces back at the start of the next session. This template runs a pinned agentmemory release as one always-on server, so every machine and teammate shares the same memory. The REST API, MCP tools and the live viewer all sit on one HTTPS address behind a generated secret.

- **Locked from the first second.** `AGENTMEMORY_SECRET` is generated at deploy. Every route that reads or writes memories needs it as `Authorization: Bearer ‹secret›`, and a request without it gets 401. Only the healthcheck and the viewer's empty page load without the secret, and the viewer asks for it before it shows anything.
- **REST API and viewer on one domain.** Upstream serves the API on port 3111 and the viewer on 3113, and its Railway notes tell you to add a TCP proxy for the viewer. This template puts both behind one gate on the Railway domain: the API under `/agentmemory/`, the viewer at `/`.
- **Memories on a volume.** Everything agentmemory keeps is stored in `/data`, which is a Railway volume, so it stays across redeploys and upgrades.
- **No API key needed.** Search runs on BM25 out of the box. You can add on-device embeddings (`EMBEDDING_PROVIDER=local`) or a provider key later.
- **A clear page instead of a crash loop.** If the secret is missing or weak, or the volume is missing, the service shows a page that says what to fix and starts nothing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agentmemory | [two-workspaces/agentmemory](https://github.com/two-workspaces/agentmemory) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port of the gate behind the Railway domain; leave it at 8080. |
| `OPENAI_API_KEY` | (secret) | Optional: OpenAI key for embeddings (EMBEDDING_PROVIDER=openai) or LLM compression. |
| `ANTHROPIC_API_KEY` | (secret) | Optional: Anthropic key for LLM compression of observations (with AGENTMEMORY_AUTO_COMPRESS=true). |
| `AGENTMEMORY_SECRET` | (secret) | Bearer secret for the REST API, the MCP tools and the viewer: clients send Authorization: Bearer <secret>. Generated; at least 32 letters or digits. |
| `EMBEDDING_PROVIDER` | - | Optional: local (on-device; 1 GB recommended), openai, gemini, voyage, cohere, openrouter. Empty = BM25 keyword search, no key needed. |
| `AGENTMEMORY_PUBLIC_URL` | - | Optional: your custom domain, e.g. https://memory.example.com. Empty uses the Railway domain. |
| `AGENTMEMORY_AUTO_COMPRESS` | false | true compresses observations with your LLM provider (costs tokens). Needs a provider key. |

## Configuration

- **Healthcheck:** `/agentmemory/livez`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/agentmemory)
