# Deploy Agent Zero v2 Autonomous AI Agent with Its Own Linux Shell on Railway

General-purpose AI agent that writes and runs code in its own container.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agent-zero-v2-autonomous-ai-agent-with-i)

## About

Agent Zero is an open-source, general-purpose AI agent that uses its own Linux environment as a tool: it writes and runs code, works in a terminal, searches the web, remembers what it learns and delegates to sub-agents. This community template runs the official Agent Zero v2 image on Railway with a login and persistent data.

Agent Zero ships as one self-contained container: the web UI and agent framework, a private SearXNG metasearch instance for web search, a headless browser, a cron daemon and a Python/Node toolchain the agent executes code in. Because the agent's "computer" is the container itself, it does not need Docker-in-Docker or a Docker socket, which makes it a good fit for Railway.

The template turns on Agent Zero's own web login with a generated password and mounts a volume at `/a0/usr`, the folder upstream uses for settings, chats, memory, knowledge, projects, plugins and the agent's working directory. The image is pinned to a release, so a redeploy never changes the version under you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Agent Zero | [baranberkay96/agent-zero-railway](https://github.com/baranberkay96/agent-zero-railway) (branch: main) (root: /services/agent-zero) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone of the agent's Linux environment. |
| `PORT` | 80 | Port of Agent Zero's web UI (fixed upstream); Railway's healthcheck and domain use it. |
| `AUTH_LOGIN` | (secret) | Web UI login user name (letters, digits, . _ @ -). |
| `AUTH_PASSWORD` | (secret) | Web UI password, generated at deploy. 12-128 characters; anything else locks the login until you fix it. A password saved later in Settings takes precedence. |
| `API_KEY_GOOGLE` | (secret) | Optional. Google Gemini API key. |
| `API_KEY_OPENAI` | (secret) | Optional. OpenAI API key. |
| `API_KEY_ANTHROPIC` | (secret) | Optional. Anthropic API key (Claude). |
| `API_KEY_OPENROUTER` | (secret) | Optional. OpenRouter API key (one key for many models). You can also add keys later in Settings. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/a0/usr`

**Category:** AI/ML · **Tags:** agent-zero, ai-agent, autonomous-agent, code-execution, llm · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/agent-zero-v2-autonomous-ai-agent-with-i)
