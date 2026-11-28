# Deploy Arch Linux Web Terminal (Browser Shell) on Railway

Persistent Arch Linux shell in your browser, password-protected, AUR-ready.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/arch-linux-web-terminal-browser-shell)

## About

An Arch Linux shell that opens in any browser. You work as the user `arch` with sudo, inside tmux, so sessions and long-running jobs survive closed tabs. A generated password protects the login, and your home directory sits on a persistent volume. base-devel, Git, Python, Node.js 24 and everyday CLI tools come preinstalled, so `makepkg` and AUR builds work out of the box.

A bare `archlinux` container on Railway has no way in except Railway's own CLI. This community template turns it into a working terminal: ttyd serves the shell over HTTPS, nginx stands in front of it and checks a password that Railway generates at deploy, and tmux keeps your work running between visits. The image builds on the official `archlinux` image from Docker Hub and runs a full `pacman -Syu` on every build, so each deploy is as current as the Arch mirrors. `/home` is a Railway volume, Railway's edge provides HTTPS, and the container restarts automatically if it stops.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Terminal | [baranberkay96/arch-terminal-railway](https://github.com/baranberkay96/arch-terminal-railway) (branch: main) (root: /services/terminal) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone of the shell, e.g. Europe/Istanbul. |
| `PORT` | 8080 | Port of the auth proxy (nginx). The public domain and healthcheck use it. ttyd stays on 127.0.0.1:7681. |
| `PASSWORD` | (secret) | Browser login password, generated at deploy (copy it from this variable). 12-256 chars; a shorter or empty one locks the login. |
| `USERNAME` | (secret) | Browser login name (letters, digits, . _ -). The Linux account is always 'arch', with sudo. |
| `TERMINAL_TMUX` | true | true: each tab attaches to a tmux session that survives closed tabs and reconnects. false: a new bash per tab. |
| `TERMINAL_FONT_SIZE` | 15 | Font size of the browser terminal (8-40). |
| `ARCH_EXTRA_PACKAGES` | - | Optional. Extra Arch packages baked into the image at build, e.g. go rust. Changing it rebuilds. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home`

**Category:** Other · **Tags:** arch, terminal, web-terminal, linux, shell · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/arch-linux-web-terminal-browser-shell)
