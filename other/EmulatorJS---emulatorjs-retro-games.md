# Deploy EmulatorJS on Railway

Play retro console games in the browser and host your own EmulatorJS CDN.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/emulatorjs-retro-games)

## About

![EmulatorJS logo](https://cdn.jsdelivr.net/gh/EmulatorJS/EmulatorJS@main/docs/Logo-light.png)

EmulatorJS is an open source, **browser-based frontend for RetroArch** that runs retro console emulators as WebAssembly, right on the visitor's device. It covers about forty systems, including NES, SNES, Nintendo 64, Game Boy, Game Boy Advance, Nintendo DS, PlayStation, PSP, Sega Genesis, Saturn, Atari, Commodore, arcade boards and DOS, with save states, shaders, cheats, touch controls and gamepad support. The project is GPL-3.0 and has about 4,300 GitHub stars. Upstream ships it as a JavaScript library, not a website, so there is no official container. This template fills that gap: one Railway service that serves the complete library as **your own CDN** and a simple player page where you pick a file from your device and it starts. Nothing is uploaded or stored on the server. It costs about $1–5/month on Railway, mostly bandwidth for the emulator cores.

---

EmulatorJS does the heavy lifting in the browser. The server only hands out static files: the loader script, the compressed cores for each system, shaders and translations. There is no game server and no per-player process, so one small container can serve many players at once. That makes hosting cheap, but a few details matter.

**Your own CDN.** Most sites that embed EmulatorJS point `EJS_pathtodata` at the project's public CDN. This deployment serves the same files from your domain, with cross-origin headers already set, so your own game pages, portfolio demos or homebrew showcases can load the library from you instead of from a third party.

**Threads need isolation.** Some cores, such as PSP and DOSBox Pure, need `SharedArrayBuffer`, which browsers only enable on cross-origin isolated pages. The player page sends the required `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy` headers, so those systems work out of the box.

**No ROMs, ever.** The template includes no games and no BIOS files, and the server has no upload endpoint. Players choose a file they own from their device. Supply only files you're entitled to use.

**Controllers and mobile.** EmulatorJS reads USB and Bluetooth gamepads through the browser's Gamepad API and shows on-screen buttons on touch screens, so the same link works on a TV browser, a tablet or a phone.

**Private or public.** Leave `AUTH_USER` and `AUTH_PASSWORD` empty for a public player and CDN. Set both to put HTTP basic auth in front of everything; the `/healthz` health check stays open so Railway can still monitor it.

Typical cost: **~$1–5/month** on Railway. The container is idle most of the time; each new player downloads the core for their system once, and Railway charges $0.05 per GB of egress.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| emulatorjs | [gridalpha/emulatorjs-railway](https://github.com/gridalpha/emulatorjs-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Caddy listens on |
| `AUTH_USER` | (secret) | Optional basic-auth username; blank is public |
| `EJS_VERSION` | - | Pin an EmulatorJS release; blank tracks stable |
| `AUTH_PASSWORD` | (secret) | Optional basic-auth password, hashed at boot |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** HTML, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/emulatorjs-retro-games)
