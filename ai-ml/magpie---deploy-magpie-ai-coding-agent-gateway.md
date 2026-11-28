# Deploy magpie on Railway

One AI gateway for Claude Code, Codex and Gemini CLI on any model

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-magpie-ai-coding-agent-gateway)

## About

Deploy magpie as a single Railway service that runs the upstream gateway with a persistent config volume and a public HTTPS domain.

This template runs one magpie service built on the upstream 0.1.2679 image, serving the browser UI and the gateway's /v1 routes on one HTTPS domain.

Railway runs the container, public domain, TLS, and persistent volume for you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| magpie | `ghcr.io/onepush-dev/magpie:0.1.2679` | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `MAGPIE_WEB_KEY` | Key for the browser UI; open https://<domain>/?k=<key> once to sign in (generated, 32 chars) |
| `MAGPIE_PUBLIC_URL` | Public HTTPS address magpie shows for its gateway and UI links (your Railway domain) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-magpie-ai-coding-agent-gateway)
