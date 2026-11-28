# Deploy HarnessRouter API for Coding Agents (Codex, Claude Code) on Railway

Self-hosted API and console for Codex, Claude Code, Hermes and Pi agents.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/harnessrouter-v038-api-for-coding-agents)

## About

HarnessRouter Community Edition (Apache-2.0) puts agent harnesses such as Codex, Claude Code, Hermes and Pi behind one OpenAI Responses-compatible API and a web console. This community template runs release 0.38.2 from upstream's published image, pinned by digest, with a persistent volume, a generated login and your own provider keys.

HarnessRouter runs three processes in one container: the console on port 3000, the gateway (the Responses API, sessions, files, streaming) and the runner, which starts each agent CLI as its own Linux user in its own workspace. Self-hosting it means a root container that can switch users, a volume for its SQLite databases, files and the CLIs it installs at first start, TLS in front of the console, a strong password and a key that encrypts stored credentials. This template sets all of that up on Railway: HTTPS domain, `/data` volume, generated password and encryption key, a healthcheck through the console to the gateway, and turn concurrency sized to the service's CPU limit instead of the host's.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| HarnessRouter | [baranberkay96/harnessrouter-railway](https://github.com/baranberkay96/harnessrouter-railway) (branch: main) (root: /services/harnessrouter) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port of the HarnessRouter console (UI and API); the public domain and the healthcheck use it. |
| `HR_BACKENDS` | claude,codex,hermes,pi,dsh,opencode,qwen,gemini,cline,omp | Agent harness CLIs installed into the volume at start (comma-separated). Each adds disk; see the README for the full list. |
| `HR_AUTH_USER` | (secret) | Console username. A username saved later under Profile replaces it. |
| `HR_SECRET_KEY` | (secret) | Encrypts stored provider keys and tokens on the volume. Generated; never change or delete it, or saved keys become unreadable. |
| `GEMINI_API_KEY` | (secret) | Optional Google AI Studio API key, used as an environment connection (Gemini CLI and others). |
| `OPENAI_API_KEY` | (secret) | Optional OpenAI API key, used as an environment connection (Codex and others). Or add keys in the console. |
| `HR_AUTH_PASSWORD` | (secret) | Console password, generated at deploy; copy it from here to sign in. A password saved under Profile replaces it. |
| `ANTHROPIC_API_KEY` | (secret) | Optional Anthropic API key, used as an environment connection (Claude Code and others). Or add keys in the console. |
| `OPENROUTER_API_KEY` | (secret) | Optional OpenRouter API key, used as an environment connection after any direct vendor key. |
| `HR_WORKSPACE_TTL_HOURS` | 72 | Idle session workspaces are removed after this many hours (they restore from checkpoints). 0 keeps them forever. |
| `HARNESS_GLOBAL_CONCURRENCY` | - | Optional cap on agent turns running at once. Empty = the service CPU limit, between 2 and 4. Extra turns wait. |

## Configuration

- **Healthcheck:** `/api/harness/v1/uhp`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** harnessrouter, coding-agents, ai-agents, codex, claude-code · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/harnessrouter-v038-api-for-coding-agents)
