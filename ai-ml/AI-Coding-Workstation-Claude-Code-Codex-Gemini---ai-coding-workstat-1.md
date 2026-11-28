# Deploy AI Coding Workstation: Claude Code, Codex, Gemini on Railway

Browser VS Code and terminal with Claude Code, Codex and Gemini CLI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ai-coding-workstat-1)

## About

A private cloud workstation for AI coding agents that you open in any browser, including on your phone. You get VS Code in the browser, a lightweight web terminal, and Claude Code, OpenAI Codex, Gemini CLI and OpenCode pre-installed, all behind one password and backed by a persistent volume.

The template builds one Ubuntu 24.04 service from a public Dockerfile. Caddy serves everything on a single HTTPS port: VS Code (code-server) at `/` with its own password page, and a ttyd web terminal at `/terminal` with basic auth (user `dev`). A random `PASSWORD` is generated for you; copy it from the service Variables. A Railway volume is mounted at `/data`, so your home folder, agent logins, shell history and projects survive redeploys. The agents update themselves in the background on every boot, and the process supervisor restarts the container if anything exits.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| AI Workstation | [nerminsabanovic31/railway-ai-coding-workstation](https://github.com/nerminsabanovic31/railway-ai-coding-workstation) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PASSWORD` | (secret) | Password for VS Code and the web terminal (terminal user: dev). Generated for you; find it in Variables after deploy. |
| `GITHUB_TOKEN` | (secret) | Optional. GitHub token so git and gh can push to your repos. |
| `GIT_USER_NAME` | - | Optional. Name used for git commits. |
| `GEMINI_API_KEY` | (secret) | Optional. Gemini API key; leave empty to sign in with Google instead. |
| `GIT_USER_EMAIL` | - | Optional. Email used for git commits. |
| `OPENAI_API_KEY` | (secret) | Optional. OpenAI API key for Codex; leave empty to sign in with ChatGPT instead. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Anthropic API key for Claude Code; leave empty to sign in with your Claude account instead. |
| `AUTO_UPDATE_AGENTS` | true | Update Claude Code, Codex, Gemini CLI and OpenCode on every boot (true or false). |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/ai-coding-workstat-1)
