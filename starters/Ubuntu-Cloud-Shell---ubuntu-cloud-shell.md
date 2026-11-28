# Deploy Ubuntu Cloud Shell on Railway

Ubuntu 26.04 shell in your browser and over SSH, with a persistent home.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ubuntu-cloud-shell)

## About

![Ubuntu logo](https://github.com/ubuntu.png)

This template gives you a **persistent Ubuntu 26.04 LTS box you can reach from any browser or over SSH**. The web terminal is served by ttyd, the MIT-licensed terminal-over-HTTP tool with about 12,600 GitHub stars, and OpenSSH listens behind a Railway TCP proxy. Both land in the same tmux session, so a job you start on your phone is still running when you SSH in from your laptop. Your home directory lives on a volume, a 24-character password is generated for every deploy, and sudo, git, curl, jq, vim, htop and rsync are already installed. It's a lightweight alternative to GitHub Codespaces or a small VPS for long-running scripts, CLI tools and a bastion inside your Railway project. Expect about $1–5/month on Railway for an idle shell, since you pay only for the CPU and memory it actually uses.

---

Sometimes you just need a Linux prompt that keeps running: a long data sync, a scraper, a CLI that needs credentials you don't want on your laptop, or a place to test commands without breaking your machine. A full VPS is more than you need for that, and managed dev environments stop when you close the tab.

**Browser and SSH, one session.** The browser terminal attaches to the tmux session `main`. Interactive SSH logins attach to the same session when `TMUX_AUTO_ATTACH` is on. Close the tab, open it again tomorrow, and the window is where you left it.

**What persists.** Everything under `/home` survives redeploys and restarts, including the SSH host keys, so the server fingerprint stays stable and your SSH client won't warn you. Packages installed with `apt` live in the container layer and disappear on the next deploy. Put tools in `~/.local/bin`, use pip or npm user installs, or fork the Dockerfile to bake packages in.

**What it isn't.** This is a container, not a virtual machine. There is no systemd, no Docker inside it, and no inbound UDP. For those, pick a VPS.

**Sizing.** An idle shell uses very little memory. Railway lets the container use more CPU and RAM, up to your plan's limits, when a build or script needs it, so you don't pick a server size in advance.

**Lock it down.** The password protects both the web terminal and SSH, and the user has passwordless sudo by default. Anyone with the URL and password has root-level control of the box, so treat the password like an SSH key. Add your public keys and turn off password SSH once you're set up.

Typical cost: **~$1–5/month** on Railway while mostly idle, more if you run heavy jobs. GitHub Codespaces bills a 2-core machine at $0.18 per hour after the free allowance.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ubuntu | `ghcr.io/onepush-dev/ubuntu-web-terminal:26.04-ttyd1.7.7` | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone of the shell. |
| `PORT` | 7681 | Port of the browser terminal; the Railway domain points here. Leave it at 7681. |
| `SSH_PORT` | 2222 | Port the SSH server listens on; the TCP proxy forwards to it. |
| `TMUX_SESSION` | main | Name of the tmux session that the browser and SSH share. |
| `SUDO_NOPASSWD` | true | Lets the shell user run sudo without typing a password. |
| `TERMINAL_USER` | (secret) | Linux account you sign in as, in the browser and over SSH. |
| `TERMINAL_TITLE` | Ubuntu 26.04 | Title shown on the browser tab. |
| `TTYD_FONT_SIZE` | 15 | Text size in the browser terminal. |
| `TMUX_AUTO_ATTACH` | true | SSH logins join the same tmux session as the browser. |
| `TTYD_MAX_CLIENTS` | 0 | Most browser tabs connected at once; 0 means no limit. |
| `SSH_PASSWORD_AUTH` | (secret) | Allows SSH with a password. Set false to allow keys only. |
| `TERMINAL_PASSWORD` | (secret) | Generated password for the browser terminal and SSH. Copy it from here. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 2222
- **Volume:** `/home`

**Category:** Starters

[View on Railway →](https://railway.com/deploy/ubuntu-cloud-shell)
