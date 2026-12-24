# Deploy DeepCode (HKUDS) AI Coding Agent on Railway

Self-host HKUDS DeepCode AI coding agent: 1-click login, Paper2Code

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deepcode-hkuds-ai-coding-agent)

## About

Self-host [DeepCode](https://github.com/HKUDS/DeepCode), the open-source AI coding agent from HKU Data Intelligence Lab, as your own private web app. You get DeepCode Web, Paper2Code (`/paper`), and a browser terminal, all behind a one-click private access link, with your sessions and projects saved on a volume.

DeepCode is built to run on your own computer: its web interface only accepts connections from that machine and signs you in with a short-lived link printed in a terminal. This template runs DeepCode 2.5.0 in the cloud instead. A small gateway sits in front of it and handles everything that would normally need a terminal:

- **One-click access.** The deploy creates a private link (`DEEPCODE_ACCESS_URL`). Open it once and you land signed in to DeepCode Web. There is no token to copy and paste.
- **Remembers your browser for 30 days**, through restarts and redeploys. DeepCode's own 12-hour web session renews by itself.
- **Password backup.** `DEEPCODE_PASSWORD` (username `deepcode`) works on any device; your browser's password manager can save it.
- **Browser terminal** at `/terminal`: a persistent tmux shell on the same domain.
- **Persistent storage.** Everything lives on a volume at `/data` (`HOME=/data`; projects in `/data/projects`).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| DeepCode | [jaswantjat/deepcode-railway](https://github.com/jaswantjat/deepcode-railway) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `DEEPCODE_PASSWORD` | (secret) |
| `DEEPCODE_USERNAME` | (secret) |
| `DEEPCODE_ACCESS_TOKEN` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/deepcode-hkuds-ai-coding-agent)
