# Deploy Proton Mail Bridge on Railway

Proton Mail bridge (hydroxide) with IMAP, SMTP and CardDAV access

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/proton-mail-bridge)

## About

Proton Mail Bridge (hydroxide) is an open-source, headless bridge for Proton Mail. It translates standard IMAP, SMTP and CardDAV into Proton Mail API calls, so any regular mail client, script or backend service can read and send Proton mail and access your contacts without Proton's official desktop app.

This template builds hydroxide from the latest Codeberg source and runs `hydroxide serve`, which serves IMAP (1143), SMTP (1025) and CardDAV ($PORT, default 8080). Proton requires an interactive login and usually a CAPTCHA, so you log in once on your own machine with `hydroxide auth`, save the bridge password it prints, and paste the base64-encoded `auth.json` into `HYDROXIDE_AUTH_JSON_B64`. On first boot the session is written to a persistent volume at `/data`, where hydroxide keeps refreshed tokens across redeploys. Clients log in with your Proton address and the bridge password, ideally over Railway's private network.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| railway-proton-mail-bridge | [ju-li/railway-proton-mail-bridge](https://github.com/ju-li/railway-proton-mail-bridge) | TCP service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `HYDROXIDE_BRIDGE_PASS` | Bridge password from hydroxide auth. Required for IMAP clients to see your mail. See README. |
| `HYDROXIDE_AUTH_JSON_B64` | Base64 of the auth.json created by running hydroxide auth locally. See README for steps. Save the bridge password it prints. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 1025, 1143
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/proton-mail-bridge)
