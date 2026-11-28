# Deploy OpenCode v1 AI Coding Agent in the Browser on Railway

Run the OpenCode coding agent 24/7 with web UI, git and a persistent disk.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opencode-v1-ai-coding-agent-in-the-brows)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opencode-v1-ai-coding-agent-in-the-brows?referralCode=20H68q)

OpenCode is an open-source AI coding agent that plans, edits files and runs commands in your projects. This template runs OpenCode 1.19.3 as an always-on server with its browser UI, password login, git and the GitHub CLI, and keeps your projects, sessions and provider logins on a persistent volume.

On a laptop, OpenCode stops when the lid closes. Hosting it on a server keeps sessions running and reachable from any browser, including a phone. This community template runs `opencode serve` from the official 1.19.3 release binary, which ships the matching web UI. OpenCode's own HTTP basic auth protects the server, with a password generated at deploy; the container refuses to start without one. A small Caddy front answers Railway's healthcheck with an authenticated probe and passes the event streams and terminal sessions through unbuffered. The agent runs as a non-root user whose home, `/data`, is the volume, so config, `auth.json`, sessions and `~/workspace` survive redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenCode | [baranberkay96/opencode-railway](https://github.com/baranberkay96/opencode-railway) (branch: main) (root: /services/opencode) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Public HTTP port (Caddy in front of OpenCode); the healthcheck and the public domain use it. |
| `GH_TOKEN` | (secret) | Optional GitHub token for gh and HTTPS git (clone/push private repos, open PRs). Use GH_TOKEN, not GITHUB_TOKEN, which OpenCode reads as a Copilot key. |
| `GIT_REPO` | - | Optional repository URL cloned once into /data/workspace on start (private repos need GH_TOKEN or an SSH key). |
| `AGENT_SUDO` | true | true gives the agent's user passwordless sudo (e.g. to apt install tools); false removes it at start. |
| `GIT_USER_NAME` | - | Optional git user.name for the agent's commits (default: OpenCode). |
| `GIT_USER_EMAIL` | - | Optional git user.email for the agent's commits (default: opencode@localhost). |
| `OPENAI_API_KEY` | (secret) | Optional. OpenAI API key. ChatGPT Plus/Pro users can log in from the web UI instead (headless device login). |
| `OPENCODE_API_KEY` | (secret) | Optional. OpenCode Zen API key for paid Zen models. OpenCode's free models need no key. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Anthropic API key for Claude models. You can also add providers later in the web UI or with `opencode auth login`. |
| `OPENCODE_LOG_LEVEL` | WARN | OpenCode server log level in the deploy logs: DEBUG, INFO, WARN or ERROR. |
| `OPENROUTER_API_KEY` | (secret) | Optional. OpenRouter API key: many model vendors behind one key. |
| `OPENCODE_SERVER_PASSWORD` | (secret) | Password for the web UI and API (HTTP basic auth, OpenCode's own server auth). Generated at deploy; the service refuses to start without it. |
| `OPENCODE_SERVER_USERNAME` | (secret) | Username for the web UI and API login. |
| `OPENCODE_DISABLE_AUTOUPDATE` | true | Turns off OpenCode's update checks and notices; the version is pinned by the image and upgraded by redeploying a newer build. |
| `GOOGLE_GENERATIVE_AI_API_KEY` | (secret) | Optional. Google AI Studio (Gemini) API key. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** opencode, ai-coding-agent, coding-agent, web-ui, llm · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/opencode-v1-ai-coding-agent-in-the-brows)
