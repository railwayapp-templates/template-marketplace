# Deploy Experiential | AI Gateway with Per-Key Budgets on Railway

OpenAI-compatible gateway for many LLMs, with per-agent keys and spend caps

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/experiential-or-ai-gateway-with-per-key-)

## About

Experiential is an open-source AI gateway. It puts OpenAI, Anthropic, Gemini, OpenRouter and your own OpenAI-compatible servers behind one OpenAI-compatible API (plus the Anthropic Messages API), and gives every user or agent its own virtual key, model access and monthly spending cap.

This template runs the official Experiential release from PyPI, with every dependency pinned by SHA-256, as one service with a Railway volume at `/data` for the gateway database. Your provider keys stay in Railway variables: Experiential stores only their names.

Things a bare Experiential deploy gets wrong on Railway, handled here:

- **It would be unreachable.** Experiential only listens on 127.0.0.1. A Caddy front door in the same container listens on Railway's port.
- **It would leak spend data.** On loopback, its usage report and metrics answer without a key. Caddy exposes only the API and health checks; the usage page sits behind an admin password generated for you.
- **It would wait for a wizard.** Setup is interactive upstream. Here it is configured from variables on every boot: providers, one alias per model in `EXP_MODELS` (with capabilities, limits and prices from Experiential's own catalog), a `default` identity and its first key, printed once in the deploy logs.
- **It would crash without a key.** Until you add a provider key, the service stays up and answers with a clear setup message instead of crash-looping.
- **It would phone home.** Anonymous telemetry is on by default upstream; this template turns it off.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| experiential | [jean82290/experiential-railway](https://github.com/jean82290/experiential-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Public port Caddy listens on; Railway routes the domain here. Keep 8080. |
| `EXP_MODELS` | openai:gpt-5.6-terra,anthropic:claude-sonnet-5-5,gemini:gemini-3.6-flash | Models to expose, comma-separated: provider:model or alias=provider:model. Providers: openai, anthropic, gemini, openrouter, endpoint. Entries without a key are skipped. |
| `GEMINI_API_KEY` | (secret) | Google Gemini API key. Optional: set at least one provider key (OpenAI, Anthropic, Gemini or OpenRouter). |
| `OPENAI_API_KEY` | (secret) | OpenAI API key. Optional: set at least one provider key (OpenAI, Anthropic, Gemini or OpenRouter). |
| `ANTHROPIC_API_KEY` | (secret) | Anthropic API key. Optional: set at least one provider key (OpenAI, Anthropic, Gemini or OpenRouter). |
| `EXP_ADMIN_PASSWORD` | (secret) | Password for the organization-wide /usage page and /metrics (user: admin). Generated for you. |
| `OPENROUTER_API_KEY` | (secret) | OpenRouter API key (hundreds of models with one key). Optional: set at least one provider key. |

## Configuration

- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/experiential-or-ai-gateway-with-per-key-)
