# Deploy Kali Linux Desktop (XFCE) in your browser on Railway

Kali Linux XFCE desktop with the top 10 security tools in any browser

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kali-linux-desktop-kde-plasma-in-your-br)

## About

A full Kali Linux desktop with XFCE, Kali's own default desktop, that runs in the cloud and opens in any modern browser. The Kali menu, theme and the kali-tools-top10 set (nmap, Metasploit, Burp Suite, Wireshark, sqlmap, John, Hydra and more) are ready, the desktop user has passwordless sudo, and everything you save survives restarts.

The template runs the open source LinuxServer.io image `nerminsabanovic31/kali-xfce:latest` as one Railway service. The Kali Linux XFCE desktop is streamed to your browser over Railway's HTTPS domain on port 3000, and HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, the desktop user's home folder, so your files, settings and browser profiles survive restarts and redeploys. The first boot takes a minute or two.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kali Linux Desktop | `ghcr.io/nerminsabanovic31/kali-xfce:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the desktop, for example Europe/Berlin or America/New_York. |
| `PGID` | 1000 | Group id the desktop runs as. Leave at 1000. |
| `PORT` | 3000 | Web port of the desktop. Railway routes your domain here. Do not change. |
| `PUID` | 1000 | User id the desktop runs as. Leave at 1000. |
| `PASSWORD` | (secret) | Login password for the desktop. Generated for you; copy it from Variables after deploy. |
| `CUSTOM_USER` | (secret) | Login username for the desktop. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/kali-linux-desktop-kde-plasma-in-your-br)
