# Deploy Agent Zero on Railway

Self-hosted general-purpose AI agent with its own Linux sandbox

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agent-zero-1)

## About

[Agent Zero](https://github.com/agent0ai/agent-zero) is an open-source, general-purpose AI agent. It runs tasks by writing and executing code in its own Linux environment, searches the web, keeps memory between chats and can use tools and sub-agents.

This template runs the official `agent0ai/agent-zero` image with a persistent volume at `/a0/usr` for settings, memory, chats and your files. The agent can run shell commands inside its container, so the web UI is protected by a login that is generated for you: open the service in Railway, go to Variables and read `AUTH_LOGIN` and `AUTH_PASSWORD`, then sign in with them. Do not remove these variables.

After signing in, open Settings and choose an LLM provider and enter its API key (OpenAI, Anthropic, OpenRouter, a local Ollama endpoint, etc.). No model key is included.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Agent Zero | `agent0ai/agent-zero:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `AUTH_LOGIN` | (secret) |
| `AUTH_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/a0/usr`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agent-zero-1)
