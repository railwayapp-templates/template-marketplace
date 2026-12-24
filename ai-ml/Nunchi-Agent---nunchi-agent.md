# Deploy Nunchi Agent on Railway

Grant and contest eligibility agent — LangChain Deep Agents dashboard

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nunchi-agent)

## About

Nunchi (눈치) is a personal agent that reads Korean grant and competition notices and decides, without being asked, whether you are eligible: act, watch, hold, or stay silent. It is built on LangChain Deep Agents and ships a Flask dashboard with 21 stored run records you can browse with no API key.

Nunchi Agent is a Python Flask app deployed from the GitHub repository lsszz2100/nunchi-agent. Railway builds it with Nixpacks straight from requirements.txt, exposes the dashboard through a public HTTP proxy on port 5057, and healthchecks the root path. The dashboard reads the stored run records in data/runs; running new agent batches needs one model API key (GEMINI_API_KEY by default, or OPENAI_API_KEY / ANTHROPIC_API_KEY).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nunchi-agent | [lsszz2100/nunchi-agent](https://github.com/lsszz2100/nunchi-agent) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 5057 | Port the Flask dashboard listens on. Must match the HTTP proxy target port (5057). |
| `GEMINI_API_KEY` | (secret) | Google Gemini API key (free at https://aistudio.google.com/apikey). Optional: the dashboard shows the 21 stored run records without any key; a key is only needed to run new agent batches (python -m nunchi.run batch). |
| `OPENAI_API_KEY` | (secret) | Alternative model provider: OpenAI API key (https://platform.openai.com/api-keys). Optional — one of GEMINI_API_KEY / OPENAI_API_KEY / ANTHROPIC_API_KEY is needed only for new agent runs; leave blank to browse the stored runs. |
| `ANTHROPIC_API_KEY` | (secret) | Alternative model provider: Anthropic API key (https://console.anthropic.com/settings/keys). Optional — one of GEMINI_API_KEY / OPENAI_API_KEY / ANTHROPIC_API_KEY is needed only for new agent runs; leave blank to browse the stored runs. |

## Configuration

- **Start command:** `flask --app web.app run --host 0.0.0.0 --port $PORT`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Python, HTML, CSS

[View on Railway →](https://railway.com/deploy/nunchi-agent)
