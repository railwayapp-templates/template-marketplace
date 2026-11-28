# Deploy Prozesswerk | (Just Updated) Text to BPMN 2.0 Diagram Generator API, Any LLM, Access Key From Boot on Railway

Prozesswerk text to BPMN 2.0 process diagram API for any LLM, key on

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/prozesswerk-or-just-updated-text-to-bpmn)

## About

**Built for an LLM agent to deploy and use.** The deploy form has one field, your own LLM API key. Everything else is generated at deploy time, and the contract below lists every address, variable name and one script that checks the service and generates a BPMN diagram.

Prozesswerk is an open-source (MIT) text-to-BPMN generator. You describe a business process in plain text, any OpenAI-compatible LLM turns it into a structured process, and Prozesswerk returns a BPMN 2.0 XML file that imports into Camunda, bpmn.io, Signavio and other BPMN tools. It also serves an in-browser bpmn-js editor with automatic layout, so a person can refine the diagram by hand.

This template runs one service: Prozesswerk (pinned to one upstream commit) in a small wrapper image, pinned by digest, with no volume because the service keeps no state. Upstream has no authentication, and `POST /api/generate` spends your LLM key, so the wrapper puts one access key in front of every route except `GET /api/health`. The key is `PROZESSWERK_PASSWORD`, generated for you at deploy time. The wrapper listens on Railway's injected `PORT` on IPv4 and IPv6, so the public domain and the private network both work. The LLM endpoint defaults to OpenAI (`https://api.openai.com/v1`, model `gpt-4o`); `LLM_BASE_URL` and `LLM_MODEL` can be added as variables to point at OpenRouter, Ollama, vLLM or any other OpenAI-compatible server.

### Agent contract

- Public URL: `PROZESSWERK_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`). It serves the BPMN editor at `/` and the API under `/api`.
- Private URL: `http://prozesswerk.railway.internal:8080` (also `PROZESSWERK_PRIVATE_URL`).
- Credentials: `PROZESSWERK_PASSWORD` (generated, 32 characters; the Basic username is `admin`) and `LLM_API_KEY` (yours, the only field the deploy form asks for).
- Auth: any one of `Authorization: Bearer $PROZESSWERK_PASSWORD`, `X-API-Key: $PROZESSWERK_PASSWORD`, or HTTP Basic `admin:$PROZESSWERK_PASSWORD` (the browser prompts for this one).
- Health: `GET /api/health` returns 200 without credentials.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| prozesswerk | `ghcr.io/bon5co/prozesswerk:0.1.0@sha256:d2168d346e10378a61a8ada8e1403c9f923bcd2b514d936bc51ca4dba7893d36` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `LLM_API_KEY` | (secret) |
| `PROZESSWERK_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/prozesswerk-or-just-updated-text-to-bpmn)
