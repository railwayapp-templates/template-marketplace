# Deploy Ubuntu SSH + Claude Code, Codex, Gemini on Railway

Ubuntu 24.04 SSH server with Claude Code, Codex, Gemini CLI, OpenCode

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ai-coding-box-ubuntu-ssh-claude-code-cod)

## About

An always-on Ubuntu 24.04 LTS box for AI coding agents. Claude Code, OpenAI Codex CLI, Gemini CLI and OpenCode are preinstalled. Connect over SSH from your own terminal or VS Code, or open the browser terminal from any device, and let agents keep working in tmux after you close your laptop. Your home folder, repos and agent logins live on a volume.

The template builds `ubuntu-24.04-ai/Dockerfile` from the open source repo github.com/nerminsabanovic31/railway-web-terminals on top of the official `ubuntu:24.04` image. [ttyd](https://github.com/tsl0922/ttyd) serves a full shell over Railway's HTTPS domain, protected by HTTP basic auth with `USERNAME` and a generated `PASSWORD` that you copy from the service Variables. The shell runs inside tmux, so closing the tab never kills your work, and the home folder lives on a volume at `/data`, so files survive restarts and redeploys. The template also runs OpenSSH on port 22 behind a Railway TCP proxy, so you can connect with any SSH client, VS Code Remote SSH, scp or rsync using the same login. Root login is disabled, and the SSH host keys are kept on the volume so your client never sees a changed key after a redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| AI Coding Box | [nerminsabanovic31/railway-web-terminals](https://github.com/nerminsabanovic31/railway-web-terminals) (root: ubuntu-24.04-ai) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone, for example Europe/Berlin or America/New_York. |
| `PORT` | 7681 | Web port of the terminal. Railway routes your domain here. Do not change. |
| `GH_TOKEN` | (secret) | Optional GitHub token for gh, git push and cloning a private GIT_REPO. |
| `GIT_REPO` | - | Optional repository URL cloned once into ~/workspace on first start. |
| `PASSWORD` | (secret) | Login password for the web terminal and SSH. Generated for you; copy it from Variables after deploy. |
| `USERNAME` | (secret) | Login name for the web terminal. It is also your Linux user. |
| `GEMINI_API_KEY` | (secret) | Optional Gemini API key for Gemini CLI. Leave empty to sign in with Google instead. |
| `OPENAI_API_KEY` | (secret) | Optional OpenAI API key for Codex. Leave empty to sign in with ChatGPT instead. |
| `AUTHORIZED_KEYS` | - | Optional SSH public keys, one per line, for key login as USERNAME. |
| `ANTHROPIC_API_KEY` | (secret) | Optional Anthropic API key for Claude Code. Leave empty to sign in with your Claude account instead. |
| `SSH_PASSWORD_LOGIN` | (secret) | Set to no to allow SSH key login only. Leave at yes to log in with PASSWORD. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 22
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile, Python

[View on Railway →](https://railway.com/deploy/ai-coding-box-ubuntu-ssh-claude-code-cod)
