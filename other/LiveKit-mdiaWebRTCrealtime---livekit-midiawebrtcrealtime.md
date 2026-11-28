# Deploy LiveKit mídia/WebRTC/realtime on Railway

Template LikeTit + Redis for WebRTC voice/video

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/livekit-midiawebrtcrealtime)

## About

Self-hosted [LiveKit](https://livekit.io) SFU for WebRTC voice/video. Works with **any** LiveKit app. Thin wrapper over `livekit/livekit-server` + Redis. No Egress/recording. Source: [github.com/jorgehenrrique/docker-livekit](https://github.com/jorgehenrrique/docker-livekit)

Railway does **not** route inbound UDP. This image detects Railway and runs **TCP-only** media through a **TCP Proxy** on container port **7881**, while signalling stays on **7880** (HTTPS / `wss://`). The template ships LiveKit plus Redis. **Generate** `LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET` on your machine **before** clicking Deploy — the template form requires both. After the service exists, attach a public domain on **7880** and a TCP Proxy on **7881**, then redeploy — without the proxy the process **exits on purpose**, so you never get a “healthy but silent” SFU. The same image runs on a VPS with real UDP via Docker Compose.

### Keep Auto Deploy enabled

After deploy: LiveKit service → **Settings → Source** → under the production branch, **Enable** Auto Deploy if it is off. Railway then pulls updates from `main` when the wrapper improves.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LiveKit | [jorgehenrrique/docker-livekit](https://github.com/jorgehenrrique/docker-livekit) | TCP service |
| Redis | `redis:8.12.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | LiveKit | 7880 | port |
| `LIVEKIT_API_KEY` | LiveKit | (secret) | generate api key |
| `LIVEKIT_FORCE_TCP` | LiveKit | auto | auto |
| `LIVEKIT_API_SECRET` | LiveKit | (secret) | generate api secret |
| `LIVEKIT_REDIS_HOST` | LiveKit | - | auto |
| `LIVEKIT_REDIS_PORT` | LiveKit | - | auto |
| `LIVEKIT_REDIS_PASSWORD` | LiveKit | (secret) | auto |
| `REDISHOST` | Redis | - | domain auto |
| `REDISPORT` | Redis | 6379 | port auto |
| `REDISUSER` | Redis | default | user check |
| `REDIS_URL` | Redis | - | url auto |
| `REDISPASSWORD` | Redis | (secret) | pass auto |
| `REDIS_PASSWORD` | Redis | (secret) | pass auto |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 7881
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/livekit-midiawebrtcrealtime)
