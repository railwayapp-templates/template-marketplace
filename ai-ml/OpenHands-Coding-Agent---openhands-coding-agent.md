# Deploy OpenHands Coding Agent on Railway

Self-hosted autonomous AI engineer. Open-source, model-agnostic, free

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openhands-coding-agent)

## About

![OpenHands](https://opengraph.githubassets.com/4a3fa291732195ae8467266dd5a49902a29d66a2efa92dcdd854c9c7a7e035f3/OpenHands/OpenHands)

**Self-host the open-source alternative to Devin — no $500/month subscription, no vendor lock-in,
no per-seat fees.**

OpenHands is the leading open-source autonomous AI software engineer with **70k+ GitHub stars**,
$18.8M in funding, and an MIT license. It writes code, runs terminal commands, browses the web,
and opens pull requests — all inside a sandboxed environment — using whatever LLM you bring.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenHands | [sahilrupani/railway-openhands](https://github.com/sahilrupani/railway-openhands) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | - |
| `RUNTIME` | local | Where OpenHands runs code; local runs it inside this container, since Railway has no Docker-in-Docker. |
| `LLM_MODEL` | - | Optional: default model, such as anthropic/claude-sonnet-4-5. You can also pick one in the app. |
| `FILE_STORE` | local | - |
| `LLM_API_KEY` | (secret) | Optional: API key for your model provider. You can also add it in the app's settings. |
| `LLM_BASE_URL` | - | Optional: custom API address for a self-hosted or OpenAI-compatible model. |
| `INTERNAL_PORT` | 3001 | - |
| `ENABLE_BROWSER` | false | - |
| `SERVE_FRONTEND` | true | - |
| `BASIC_AUTH_USER` | (secret) | - |
| `FILE_STORE_PATH` | /.openhands | - |
| `SANDBOX_USER_ID` | 0 | - |
| `PYTHONUNBUFFERED` | 1 | - |
| `RUN_AS_OPENHANDS` | false | - |
| `BASIC_AUTH_PASSWORD` | (secret) | - |
| `SKIP_DEPENDENCY_CHECK` | 1 | - |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/.openhands`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/openhands-coding-agent)
