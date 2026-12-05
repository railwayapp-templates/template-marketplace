# Deploy kosa8 code runner on Railway

Run AI-written code in sealed kosa8 microVM sandboxes via HTTP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kosa8-code-runner)

## About

kosa8 code runner is a small HTTP API your AI agents call to run code they wrote. Each request runs in a fresh kosa8 microVM sandbox with its own Linux kernel, and the sandbox is deleted afterwards, so untrusted or AI-written code never runs inside your Railway project, its variables or its network.

The service is one Node.js file with no dependencies. Railway builds it from the kosa8ai/railway-kosa8 repository, gives it a public HTTPS domain and checks /health before each deploy goes live. You paste a kosa8 Cloud API key (free Starter account at app.kosa8.com, no card) and Railway generates RUNNER_TOKEN, the bearer token callers send. POST /run with code and a language; the answer is the output, exit code and files from the sandbox. The page at / lets you try it in a browser.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| railway-kosa8 | [kosa8ai/railway-kosa8](https://github.com/kosa8ai/railway-kosa8) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `RUNNER_TOKEN` | (secret) | Bearer token callers send to POST /run (generated for you) |
| `KOSA8_API_KEY` | (secret) | Your kosa8 Cloud API key: app.kosa8.com, API keys (Starter is free, no card) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** JavaScript

[View on Railway →](https://railway.com/deploy/kosa8-code-runner)
