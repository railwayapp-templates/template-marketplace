# Deploy ParrotOS on Railway

Parrot OS Core and Security: web terminal, SSH, pentest tools that persist.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/parrotos)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/parrotos?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=parrotos)

ParrotOS (Parrot Security) is a Debian-based Linux distribution for penetration testing, security research and privacy. This template gives you an always-on Parrot OS 7 shell, built on the official `parrotsec/core` image, that you open in a browser tab or over SSH. The command-line tools most people install the Security edition for are already there, and anything you `apt install` on top comes back after a redeploy.

One service, one volume at `/root`. You reach the box in two ways:

- **The Railway domain** is a password-protected web terminal.
- **SSH** goes through Railway's TCP proxy.

Every browser tab attaches to the same `tmux` session, so a scan keeps running when you close the tab and is still there when you come back.

What persists:

- **Your home directory** (`/root`) lives on the volume: scripts, loot, wordlists, dotfiles, shell history.
- **Packages you `apt install`** are recorded on the volume, together with any apt sources and keys you added, and reinstalled on boot.
- **SSH host keys**, so clients don't warn after a redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| parrotos | `ghcr.io/two-workspaces/parrotos:76a9309` | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the box. |
| `PORT` | 7681 | Port of the browser terminal. Do not change. |
| `WEB_USER` | (secret) | Username for the browser terminal login. |
| `PARROT_TOOLS` | - | Optional. Extra packages to install at boot, space-separated: Security edition groups such as `parrot-tools-web parrot-tools-password`, or `metasploit-framework`. Needs the Hobby plan or larger. |
| `WEB_PASSWORD` | (secret) | Password for the browser terminal login. This gates root access to the box - keep it strong. |
| `ROOT_PASSWORD` | (secret) | Password for `ssh root@<tcp-proxy-host> -p <port>`. Clear it to allow key-only SSH login. |
| `AUTHORIZED_KEYS` | - | SSH public key(s), one per line, for key-based root login. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 22
- **Volume:** `/root`

**Category:** Other

[View on Railway →](https://railway.com/deploy/parrotos)
