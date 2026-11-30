# Deploy Cezar on Railway

Password-protected control centre for Claude Code, Codex and other agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cezar-1)

## About

Cezar is an open-source (MIT) control centre for coding agents such as Claude Code and Codex. You add a project, type a task, pick a workflow and watch the agent work live: its text, tool calls, tokens and cost. Tasks can run in their own git worktrees, open pull requests, and follow schedules or GitHub events.

Cezar has no login of its own, and its documentation says never to expose it to the internet without a gate in front. This template adds one. A Caddy server is the only public entry point and asks for a username and password on every request; Railway generates a random 24-character password for each deploy. Cezar listens only inside the container, in hosted mode. A volume at /data keeps agent logins, Cezar's state and your projects across restarts, and an unauthenticated /healthz endpoint lets Railway check that the service is up. If the password is missing or shorter than 12 characters, the service refuses to start instead of running without the gate.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cezar | [ashutoshanand13/cezar-railway](https://github.com/ashutoshanand13/cezar-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Public port Caddy listens on. Leave as 8080. |
| `GITHUB_TOKEN` | (secret) | Optional. Lets Cezar read issues and open pull requests. |
| `CEZAR_PASSWORD` | (secret) | Sign-in password for the Cezar front door. Generated for you; at least 12 characters or the service will not start. |
| `CEZAR_USERNAME` | (secret) | Sign-in name for the Cezar front door. Letters, digits, dot, dash or underscore. |
| `OPENAI_API_KEY` | (secret) | Optional. Use Codex with an API key instead of signing in. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Use Claude Code with an API key instead of signing in. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/cezar-1)
