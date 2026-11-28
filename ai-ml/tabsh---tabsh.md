# Deploy tabsh on Railway

Browser terminal and kanban board for Claude Code, Codex and other agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tabsh)

## About

tabsh puts your shells and coding agents in a browser tab, with a kanban board that tracks every card: what is running, what needs you, and what is done. This template runs it on Railway as a persistent cloud dev box you can open from any browser, behind a password.

tabsh is a small Rust daemon that runs real PTY shells and serves its own web app. Upstream it listens on 127.0.0.1 only, so this template puts Caddy in front of it in the same container. Caddy adds a password login, answers Railway's healthcheck, and forwards everything else to tabsh. Your home directory lives on a volume at `/data/home`, so shells, scrollback, cloned repos, installed CLIs and agent logins all survive redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| tabsh | `ghcr.io/hmseeb/tabsh-railway:1.5.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Caddy listens on (the domain targets it) |
| `TABSH_USER` | (secret) | Username for the browser login |
| `TABSH_PASSWORD` | (secret) | Password for the browser login (user: admin). Generated per deploy; read it from the Variables tab. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/tabsh)
