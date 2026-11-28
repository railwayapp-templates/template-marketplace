# Deploy Parrot OS 7 Security Web Terminal (Browser Shell) on Railway

Parrot OS security shell in a browser tab: nmap, sqlmap, ffuf, hydra.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/parrot-os-7-security-web-terminal-browse)

## About

A Parrot OS 7 shell in your browser with a curated set of Parrot's command-line security tools: nmap, sqlmap, ffuf, gobuster, nuclei, subfinder, amass, hydra, john, hashcat, netexec, impacket and searchsploit. tmux keeps sessions and long scans running when you close the tab. A generated password protects the shell, and your home directory lives on a persistent volume. Need Metasploit or a whole Parrot tool group? Name it in one variable and Railway builds it into the image.

A browser shell needs a long-running Linux container, a terminal server, a real login in front of it, TLS, and storage that survives rebuilds. This community template builds on the official `parrotsec/core` 7.4 image (pinned by digest) and installs the tools from the Parrot archive. The full `parrotsec/security` image is about 5 GB compressed, more than Railway's Trial and Free plans can build, so this template ships a smaller curated set (about 1 GB) that deploys on every plan. ttyd serves the shell on loopback only. nginx in front of it checks a password Railway generates at deploy, so the login never shows up in logs. You work as the user `parrot` with sudo, and `/home` is a Railway volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Terminal | [baranberkay96/parrot-terminal-railway](https://github.com/baranberkay96/parrot-terminal-railway) (branch: main) (root: /services/terminal) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone of the shell, e.g. Europe/Istanbul. |
| `PORT` | 8080 | Port of the auth proxy (nginx). The public domain and healthcheck use it. ttyd stays on 127.0.0.1:7681. |
| `PASSWORD` | (secret) | Browser login password, generated at deploy (copy it from this variable). 12-256 chars; a shorter or empty one locks the login. |
| `USERNAME` | (secret) | Browser login name (letters, digits, . _ -). The Linux account is always 'parrot', with sudo. |
| `TERMINAL_TMUX` | true | true: each tab attaches to a tmux session that survives closed tabs and reconnects. false: a new bash per tab. |
| `TERMINAL_FONT_SIZE` | 15 | Font size of the browser terminal (8-40). |
| `PARROT_EXTRA_PACKAGES` | - | Optional. Extra Parrot packages baked into the image at build, e.g. metasploit-framework or parrot-tools-web. Changing it rebuilds. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home`

**Category:** Other · **Tags:** parrot, parrot-os, parrotsec, terminal, web-terminal · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/parrot-os-7-security-web-terminal-browse)
