# Deploy Capy Host on Railway

Capy Host [Nov '26] (AI Coding Agents/Cloud Dev Box/1-Click Pair) Self Host

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/capy-host)

## About

Run [Capy](https://capy.ai)'s AI coding agents on an always-on cloud server instead of your laptop. This template installs the official Capy Dock CLI on a persistent Railway service and pairs it to your Capy workspace, so it shows up under **Run on** next to your other devices. Your AI coding threads keep running when your laptop is closed, asleep or offline, and the agents work in a clean Linux environment with `git`, Node.js and Python ready.

**Pairing takes one click.** After the first deploy, open the deploy logs, click the `[pairing]` link, and approve it in your browser. The template answers Dock's confirmation prompt for you, then logs `Connected  in `. No terminal, no SSH, no tokens to copy.

[Capy](https://capy.ai) runs coding threads on a device you choose. Dock is the small CLI that turns a machine into one of those devices: while `capy dock` runs, the machine is online in Capy, and when it stops, the machine goes offline. A laptop that sleeps or loses Wi-Fi drops off. A server does not.

This template builds a Debian image with everything Dock needs (`git`, `gh`, Node.js 22, Python 3, build tools, `tmux`), installs Dock as an unprivileged `capy` user (Dock refuses to run as root), and keeps `capy dock` alive in a `tmux` session that restarts if it exits. Pairing, worktrees and your linked folders live on a persistent volume, so redeploys and restarts stay paired.

The host connects outward to `api.capy.ai`. It needs no public domain, no open ports and no inbound networking.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Capy Host | [kadumedim/capy-railway-host](https://github.com/kadumedim/capy-railway-host) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port of the web terminal |
| `TERMINAL_PASSWORD` | (secret) | Password for the web terminal |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/capy`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/capy-host)
