# Deploy Claude Code SSH on Railway

Run Claude Code from your phone over hardened, post-quantum SSH.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/claude-code-mobile)

## About

Claude Code SSH puts Anthropic's Claude Code CLI on an always-on Railway service you can reach over SSH from your phone, tablet, or laptop. Sessions survive dropped connections, and your projects, login, and keys live on a persistent volume. Hardened, post-quantum SSH is on by default.

Claude Code needs a terminal. That's easy at your desk and awkward everywhere else. Claude Code SSH packages Claude Code into a hardened container that you SSH into from any device. Your tmux sessions keep running through WiFi switches, app closures, and Railway redeploys, so you can reconnect and pick up where you left off. The template already creates the TCP proxy on port 22 and a volume at `/data`. Paste your SSH public key into `SSH_PUBLIC_KEY`, connect with the host and port Railway shows, and run `claude`. Prefer infrastructure as code? The repository describes the same setup in a Railway IaC file, `.railway/railway.ts`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| claude-code-ssh | [Ntelikatos/claude-code-ssh](https://github.com/Ntelikatos/claude-code-ssh) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | - | Optional. Timezone, e.g. Europe/London. Default: UTC. |
| `GITHUB_TOKEN` | (secret) | Optional. Fine-grained GitHub token scoped to the repos Claude Code may clone and push. |
| `NODE_VERSION` | - | Optional. Node.js version to switch to at boot (e.g. 24, 22). Default: 26 LTS. |
| `PNPM_VERSION` | - | Optional. pnpm version installed with npm at boot (e.g. 11, 10.34.9). Default: 12.16.1. |
| `SSH_PUBLIC_KEY` | - | Your SSH public key(s), one per line (Ed25519 recommended). Required to log in as user claude. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Claude Console API key. Skip it if you sign in with a Claude subscription via claude auth login. |

## Configuration

- **TCP Proxies:** 22
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile, TypeScript

[View on Railway →](https://railway.com/deploy/claude-code-mobile)
