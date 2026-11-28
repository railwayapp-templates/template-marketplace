# Deploy Kali Linux KDE Desktop in Your Browser on Railway

Kali Linux KDE desktop with Kali's top 10 tools, in a browser tab.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kali-linux-20263-kde-desktop-in-your-bro)

## About

A Kali Linux (kali-rolling) desktop with KDE Plasma that you open in a browser tab. It comes with Firefox, Dolphin and Konsole, Kali's top 10 tools (`kali-tools-top10`: Metasploit, Burp Suite, nmap, sqlmap, Hydra, John the Ripper, Wireshark, Aircrack-ng, NetExec, Responder) and gobuster, ffuf, dirb, whatweb, searchsploit and the Kali wordlists. More Kali packages are one variable away. A generated password protects it, and your home directory (files, settings, browser profile) lives on a persistent volume.

A browser desktop needs a display server, a desktop session, a streaming server, a login in front of it, and storage that outlives rebuilds. This community template builds Kali's KDE desktop the way linuxserver.io builds its `kali-linux` image, on the same base (`baseimage-selkies`, pinned by digest), and streams it with Selkies over a single HTTPS WebSocket. The tool set is smaller than linuxserver.io's so the image fits Railway's Trial and Free plans. Railway runs its own init as PID 1, which the image's s6-overlay init refuses to run under, so a small start script brings up the image's own services under s6 supervision instead. nginx requires a login on every page except `/healthz`. `/config` (the home directory) is a Railway volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Desktop | [baranberkay96/kali-desktop-railway](https://github.com/baranberkay96/kali-desktop-railway) (branch: main) (root: /services/desktop) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Etc/UTC | Time zone of the desktop clock and apps, e.g. Europe/Istanbul. |
| `PORT` | 3000 | Port of the desktop's web server (nginx). The public domain and the healthcheck use it. 3001 and 8082 are used internally. |
| `TITLE` | Kali Linux KDE Desktop | Browser tab title of the desktop page. |
| `PASSWORD` | (secret) | Browser login password, generated at deploy (copy it from this variable). Min 8 chars, 12+ recommended. Without a valid one the login stays locked. |
| `CUSTOM_USER` | (secret) | Browser login name (letters, digits, . _ @ -). The Linux account inside the desktop is 'abc', with passwordless sudo. |
| `APT_PACKAGES` | - | Optional. Kali packages (space-separated) reinstalled in the background after every redeploy, e.g. 'seclists nikto'. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Tags:** kali, kali-linux, security, pentest, kde · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/kali-linux-20263-kde-desktop-in-your-bro)
