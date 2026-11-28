# Deploy Pilot Router on Railway

Tiny model router on your own Railway, with your own keys

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pilot-router)

## About

Pilot Router is a tiny model router you run on your own Railway project, with your own keys. Simple text tasks are answered by Gemini; tasks that need Claude wait in a queue that your own Claude scheduled task fetches, so the paid Anthropic API is never called. One Python file, standard library only.

The template deploys a single service built from a small Dockerfile (Python 3.11, nothing to install) and gives it a public address. You fill in `GEMINI_API_KEY` with your own Gemini key; `ROUTER_TOKEN`, the password for calls to the router, is generated for you. The keys stay only on your Railway service. The service answers `GET /health` (open, never shows a key), `POST /route` and the Claude queue routes `GET /claude/pendentes` and `POST /claude/feito`, all three protected by the token. The queue lives in memory, so there is no database or volume to manage. Railway and Gemini are billed to your own accounts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pilot-router | [omgorganizeme/pilot-router](https://github.com/omgorganizeme/pilot-router) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ROUTER_TOKEN` | (secret) |
| `GEMINI_API_KEY` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/pilot-router)
