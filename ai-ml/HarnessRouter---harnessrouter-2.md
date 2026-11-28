# Deploy HarnessRouter on Railway

Self-hosted API for Codex, Claude Code & OpenCode agents. Lean & tested

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/harnessrouter-2)

## About

HarnessRouter is the self-hosted unified interface for agent harnesses: run Codex, Claude Code, OpenCode and more through one OpenAI Responses-compatible API, with persistent sessions, streaming, files, cancellation and structured failures. This template deploys HarnessRouter Community Edition with a generated console password, a generated encryption key, a lean set of agent CLIs and a persistent volume. It is community-maintained, not affiliated with or endorsed by HarnessRouter, and ships its own generic icon.

HarnessRouter runs as one container: a Next.js console on the public port, plus a gateway and an agent runner on loopback. SQLite databases, files, workspaces, the secret store and the installed agent CLIs all live on one Railway volume at `/data`. The agent CLIs are not in the image; the container installs them into the volume on first boot. Upstream installs 26 by default (several GB). This template installs three (`claude,codex,opencode`, about 750 MB), so the first boot takes about 2 minutes and fits a Hobby volume. Add more any time with `HR_BACKENDS`. The upstream default login (`harnessrouter`/`harnessrouter`) is replaced with a generated password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| app | `harnessrouter/harnessrouter:0.36.0@sha256:42223fddfb1dcad128d1943ab4f8306ec905eeaf282da64417c995d814af24d7` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port Railway routes traffic and health checks to (keep it 3000, the console's port). |
| `HR_BACKENDS` | claude,codex,opencode | Agent CLIs installed into the volume on boot, comma-separated. Add more (e.g. gemini,hermes,pi) and redeploy; each uses disk. |
| `HR_AUTH_USER` | (secret) | The console username you sign in with. |
| `HR_SECRET_KEY` | (secret) | Encrypts stored database connection strings, generated. Keep it unchanged across upgrades. |
| `HR_AUTH_PASSWORD` | (secret) | The console password, generated. Copy it to sign in. A password changed on the Profile page overrides this. |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/harnessrouter-2)
