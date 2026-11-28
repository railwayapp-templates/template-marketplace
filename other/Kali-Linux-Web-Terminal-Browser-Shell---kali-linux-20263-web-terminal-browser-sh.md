# Deploy Kali Linux Web Terminal (Browser Shell) on Railway

Kali shell in your browser: nmap, sqlmap, ffuf, hydra. Password-protected.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kali-linux-20263-web-terminal-browser-sh)

## About

A Kali Linux (kali-rolling) shell you open in any browser, with the command-line tools people reach for first: nmap, sqlmap, ffuf, gobuster, feroxbuster, nuclei, hydra, john, netexec, impacket and searchsploit. The shell runs in tmux, so sessions and long scans survive closed tabs. A generated password protects it, and your home directory sits on a persistent volume. Need Metasploit or the full Kali tool set? Name it in one variable and Railway bakes it into the image.

A web terminal needs a long-running Linux container, a terminal server, real authentication in front of it, TLS, and storage that outlives rebuilds. This community template builds on the official `kalilinux/kali-rolling` image (pinned by digest) and serves the shell with ttyd. nginx stands in front of ttyd and checks a password that Railway generates at deploy, so the login never shows up in logs. You work as the user `kali` with sudo, and `/home` is a Railway volume. Railway's edge provides HTTPS.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Terminal | [baranberkay96/kali-terminal-railway](https://github.com/baranberkay96/kali-terminal-railway) (branch: main) (root: /services/terminal) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone of the shell, e.g. Europe/Istanbul. |
| `PORT` | 8080 | Port of the auth proxy (nginx). The public domain and healthcheck use it. ttyd stays on 127.0.0.1:7681. |
| `PASSWORD` | (secret) | Browser login password, generated at deploy (copy it from this variable). 12-256 chars; a shorter or empty one locks the login. |
| `USERNAME` | (secret) | Browser login name (letters, digits, . _ -). The Linux account is always 'kali', with sudo. |
| `TERMINAL_TMUX` | true | true: each tab attaches to a tmux session that survives closed tabs and reconnects. false: a new bash per tab. |
| `TERMINAL_FONT_SIZE` | 15 | Font size of the browser terminal (8-40). |
| `KALI_EXTRA_PACKAGES` | - | Optional. Extra Kali packages baked into the image at build, e.g. metasploit-framework. Big metapackages (kali-linux-headless) need Hobby. Changing it rebuilds. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home`

**Category:** Other · **Tags:** kali, kali-linux, terminal, web-terminal, ttyd · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/kali-linux-20263-web-terminal-browser-sh)
