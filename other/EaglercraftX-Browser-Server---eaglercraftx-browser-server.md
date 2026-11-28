# Deploy EaglercraftX Browser Server on Railway

EaglercraftX browser-play Minecraft server: vendored jars, zero prompts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/eaglercraftx-browser-server)

## About

One service, one volume at /data, one public HTTP domain (browser + WebSocket) and one TCP proxy (Java Edition) — both targeting the same internal port 8080, because EaglercraftXServer injects its browser listener into the Paper server channel: one port serves Minecraft protocol, HTTPS landing page, and WebSocket game traffic at once.

The image builds in two stages. Stage one verifies every vendored jar against CHECKSUMS.txt, runs PaperClip once to pre-patch Paper 1.12.2 (the single Mojang CDN fetch happens in the builder, never at boot), and performs one seed boot that generates the plugin configs, then patches every network fetch off: EaglerX update checker off, update-certificate downloads off, GeoIP off, metrics off — and no SkinsRestorer anywhere (it self-updates at boot; that artifact churn is deliberately not reproduced). Stage two is a small temurin 17 JRE with the seed and a cgroup-aware entrypoint.

At boot the entrypoint seeds /data once from the image (marker-guarded — it never re-fires, so world, accounts, and configs persist across redeploys), computes the JVM heap from the container's cgroup memory limit (half the limit, 512 MB floor, 4 GB cap, -Xms256m, no AlwaysPreTouch), prints the join banner, then execs Paper. Worlds are generated on the volume at first boot, not baked into the image.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| eaglercraftx | [lNamelessl/eaglercraftx-railway-template](https://github.com/lNamelessl/eaglercraftx-railway-template) | TCP service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 8080
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile, HTML

[View on Railway →](https://railway.com/deploy/eaglercraftx-browser-server)
