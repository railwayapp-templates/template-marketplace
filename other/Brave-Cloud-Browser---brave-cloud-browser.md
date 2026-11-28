# Deploy Brave Cloud Browser on Railway

Run a private Brave browser in the cloud and use it from any tab.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/brave-cloud-browser)

## About

![Brave logo](https://github.com/brave.png)

Brave is a fast, privacy-focused web browser built on Chromium, with built-in ad and tracker blocking, fingerprinting protection and private windows with Tor. This template runs a **full Brave desktop browser in the cloud** and streams it to any modern browser tab, so you can open a persistent, isolated browser from a laptop, tablet or locked-down work machine. It uses the LinuxServer.io Brave image, built on the Selkies streaming platform, with a password-protected login and a volume that keeps your profile, bookmarks, extensions and sessions between restarts. The Brave browser is open source under MPL-2.0 with about 24,300 GitHub stars, and the LinuxServer.io image is GPL-3.0. Hosted cloud browsers and virtual desktops usually charge per hour or per seat. Brave on Railway costs about $10–25/month depending on the memory and CPU you give it.

---

A browser that runs on a server instead of your own device is useful whenever the local machine is the problem: it is slow, shared, locked down, or you simply want a clean, separate identity that is the same everywhere.

**Persistent profile.** Bookmarks, history, logins, cookies and extensions live on the Railway volume, so the browser is exactly as you left it on every visit.

**Use it from anywhere.** Open the URL from any device with a modern browser. Nothing to install on the client.

**Isolation.** Downloads, scripts and trackers run in the container, not on your laptop, which keeps risky browsing away from your own device.

**Brave Shields.** Ad, tracker and fingerprinting protection work out of the box, so cloud browsing stays quiet and fast.

**Clipboard, audio and files.** The Selkies web client supports copy and paste, sound, file upload and download, and full-screen mode.

**Hardened desktop.** `HARDEN_DESKTOP` is on, which turns off desktop extras such as the terminal so the session is mostly just the browser.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| brave | `ghcr.io/linuxserver/brave:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Asia/Jakarta | Timezone |
| `PGID` | 1000 | Application Group ID |
| `PORT` | 3000 | Railway HTTP Port |
| `PUID` | 1000 | Application User ID |
| `PASSWORD` | (secret) | Auto-generated Login Password |
| `CUSTOM_PORT` | 3000 | LinuxServer Web Interface Port |
| `CUSTOM_USER` | (secret) | Web Login Username |
| `HARDEN_DESKTOP` | true | Restrict Desktop Features |
| `SELKIES_ENABLE_SHARING` | false | Disable Desktop Session Sharing |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/brave-cloud-browser)
