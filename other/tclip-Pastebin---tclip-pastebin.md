# Deploy tclip Pastebin on Railway

tclip pastebin reachable only on your tailnet, with pastes on a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tclip-pastebin)

## About

tclip is a small, self-hosted pastebin for your Tailscale network (tailnet). It joins the tailnet as its own device, `paste`, and serves only there, so you and your team open `http://paste` and share text, logs and Markdown without putting anything on the internet. This template runs the official tclip image pinned by digest, with a volume that keeps your pastes and the device's identity.

This template is independent and not affiliated with or endorsed by Tailscale Inc. Tailscale is a registered trademark of Tailscale Inc.

The template deploys one tclip service with a 5,000 MB volume at `/data`, which holds the SQLite paste database and the device's Tailscale state. It gets no public domain and listens on nothing outside the tailnet. Before deploying, generate an auth key in the Tailscale admin console under Settings → Keys: one-off, not ephemeral, and ideally tagged (for example `tag:tclip`) so the device's key does not expire. Paste it into `TS_AUTHKEY`. tclip uses it once; after that the state on the volume signs the device in, so it keeps its name and address across restarts and redeploys. Your tailnet policy decides who can reach it; tclip shows who created each paste and lets only the author delete it. MagicDNS must be on. With HTTPS certificates enabled for the tailnet, tclip also serves `https://paste.your-tailnet.ts.net` (with your tailnet's own name).

There is no health check, because tclip has no address Railway can probe: confirm the deploy by finding `paste` in the admin console's Machines list. A wrong key does not crash tclip, it just never joins. If the name `paste` is taken in your tailnet, set `TSNET_HOSTNAME` to a free name first. Do not add `USE_FUNNEL` unless you want individual pastes on the public internet: tclip turns it on when the variable exists, even as `USE_FUNNEL=false`. For a Headscale tailnet, set `TSNET_CONTROL_URL` to your server's URL.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| tclip | `ghcr.io/tailscale-dev/tclip:latest@sha256:f8333b628be4cf88ca353ba6d1c48adcac6c53ae43852dd5ce861f4a459d1cef` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `DATA_DIR` | /data | Volume path for the paste database and the tailnet node state. Keep it at the volume mount, /data. |
| `TS_AUTHKEY` | - | Tailscale auth key (tskey-auth-...) from the admin console. Use a one-off, non-ephemeral key, ideally tagged. |
| `TSNET_HOSTNAME` | paste | Device name on your tailnet; open http://paste once the node joins. Change it if paste is taken. |
| `TSNET_CONTROL_URL` | - | Leave empty for Tailscale. Set to your Headscale server URL to join a Headscale tailnet instead. |

## Configuration

- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/tclip-pastebin)
