# Deploy Microsoft Edge on Railway

Microsoft Edge in the cloud, from any device. Private, always-on browser.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/microsoft-edge-cloud-browser)

## About

![Selkies web interface streaming a desktop browser session](https://raw.githubusercontent.com/selkies-project/selkies/main/docs/assets/screenshot.jpg)

Run a full desktop Microsoft Edge browser on a server and use it from any device. This template packages the LinuxServer.io Edge image (**200,000+ Docker pulls**) and streams it to your browser over WebSockets, with your profile, extensions and logins kept on a volume. A Windows 365 Cloud PC starts at $36 per user per month — run a private cloud browser on Railway for ~$8–20/month and keep sessions open 24/7.

---

Running a browser on a server normally means a virtual display, a streaming stack, WebSocket-friendly proxying, a login in front of it, and shared-memory tweaks so Chromium-based browsers don't crash in containers. Doing that by hand is fiddly, and a mistake leaves an open browser on the internet.

On Railway, the service gets an HTTPS domain, a generated `PASSWORD`, `--disable-dev-shm-usage` already set in `EDGE_CLI` for container stability, and a `/config` volume for everything worth keeping. Open the URL, log in, and Edge is running.

**The password is the whole security model.** An exposed cloud browser can be used as a proxy by anyone who gets in, so keep `PASSWORD` strong and private. Rendering is CPU-only (no GPU), so it's fine for browsing and light video but not for WebGL-heavy work, and traffic comes from Railway's datacenter IPs, which some streaming sites block. This is an unofficial packaging; it isn't made or endorsed by Microsoft.

Typical cost: **~$8–20/month** on Railway depending on how many tabs you keep open. Windows 365 Business starts at $36 per user per month, and Browserling's testing plans start at $12/month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| edge | [two-workspaces/edge](https://github.com/two-workspaces/edge) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone the browser and its websites see. |
| `PORT` | 3000 | Port Microsoft Edge listens on inside the container; the Railway domain points here. Leave it at 3000. |
| `EDGE_CLI` | --disable-dev-shm-usage | Extra Edge launch flags. Keep --disable-dev-shm-usage, since Railway's shared memory is small. |
| `PASSWORD` | (secret) | Generated password for the browser login; copy it from here to sign in. |
| `CUSTOM_USER` | (secret) | Username for signing in to the browser page. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/microsoft-edge-cloud-browser)
