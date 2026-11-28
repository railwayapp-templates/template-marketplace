# Deploy HarnessRouter Codex API on Railway

Call the Codex agent from your app through one Responses API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-harnessrouter-codex-cli-as-api)

## About

This template runs HarnessRouter with the Codex CLI wired in as an API backend, so your app can call a Codex agent through one Responses-style endpoint.

You own the whole stack with this template: the Console, the Responses-compatible Gateway and the Runner that executes Codex in per-session workspaces all live in one container, and your OpenAI key, sessions and files sit on its /data volume.

Railway builds the pinned image, exposes the Console on a public domain, runs the /login health check and keeps the volume attached across restarts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| HarnessRouter | `ghcr.io/onepush-dev/harnessrouter:0.37.13` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HR_SECRET_KEY` | (secret) | Secret key that signs session cookies and encrypts stored provider credentials. Generated at deploy; keep it stable or existing sessions and saved keys stop working. |
| `HR_AUTH_PASSWORD` | (secret) | Password for the console's single operator account (username: harnessrouter). Generated at deploy; change it later from the Profile page. |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-harnessrouter-codex-cli-as-api)
