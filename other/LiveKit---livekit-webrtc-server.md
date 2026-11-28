# Deploy LiveKit on Railway

Realtime video, audio and voice-agent server with recording to a bucket.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/livekit-webrtc-server)

## About

![LiveKit logo](https://cdn.simpleicons.org/livekit/white.svg)

LiveKit is an open source **WebRTC media server** that moves live audio, video and data between browsers, mobile apps and programs in real time. It's a Selective Forwarding Unit written in Go: each participant sends one stream up and LiveKit forwards it to everyone else, so rooms stay light on the client as they grow. LiveKit is Apache-2.0, has about 22,000 GitHub stars, and powers video calls, live classes, telehealth, robotics and **realtime AI voice agents** built with the LiveKit Agents framework. This template deploys the full production shape on Railway: the media server, Redis for room routing, the LiveKit Egress worker for recordings and RTMP streaming, and a Railway object storage bucket for the files. LiveKit Cloud's paid plans start at $50/month. Self-hosting on Railway costs roughly $10–40/month plus bandwidth, with no per-minute charges.

---

WebRTC usually runs over UDP. **Railway doesn't route inbound UDP**, so this template runs LiveKit in TCP-only mode: browsers connect to the public HTTPS domain for signalling, and media flows over ICE/TCP through a Railway TCP proxy. The wrapper's entrypoint works out the proxy's public address and port on every boot and tells LiveKit to advertise them, so clients get candidates that actually connect.

**What TCP-only means.** Calls work in every modern browser and SDK, and TCP often gets through corporate firewalls that block UDP. On lossy mobile networks, TCP can add delay compared with UDP, so test with your real users. For very large or latency-critical events, a host with UDP is the better fit.

**Recording and streaming.** Egress joins a room like a hidden participant, mixes or captures tracks, and writes MP4 or other files to the bucket, or pushes the output to an RTMP endpoint such as YouTube. Without a bucket, recordings would vanish when the container restarts; this template wires the bucket in for you.

**Voice AI agents.** LiveKit Agents (Python or Node.js) connects to this server with the same API key and secret. Your agent joins a room, listens to the user, sends audio to speech-to-text, a language model and text-to-speech, and talks back with low latency. The agents run as your own separate service.

**Tokens, not passwords.** Clients join rooms with short-lived access tokens that your backend signs with the API secret. Never ship the secret to a browser.

Typical cost: **~$10–40/month** on Railway for the four pieces at small scale, plus $0.05 per GB of egress bandwidth. Media is the big variable: a 720p video stream is roughly 1–2 Mbps per subscriber. LiveKit Cloud is free up to 5,000 WebRTC minutes, then $50/month for Ship and $500/month for Scale.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Egress | [gridalpha/livekit-railway](https://github.com/gridalpha/livekit-railway) | Worker |
| LiveKit | [gridalpha/livekit-railway](https://github.com/gridalpha/livekit-railway) | TCP service |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Egress | 8080 | Port of the Egress health check. Leave it at 8080. |
| `LIVEKIT_WS_URL` | Egress | - | Public WebSocket address of the LiveKit service that Egress records from. |
| `LIVEKIT_API_KEY` | Egress | (secret) | Same API key as the LiveKit service, referenced automatically. |
| `EGRESS_S3_BUCKET` | Egress | - | Bucket where finished recordings are uploaded. |
| `EGRESS_S3_REGION` | Egress | - | Region of the recordings bucket. |
| `EGRESS_S3_SECRET` | Egress | (secret) | Secret key of the recordings bucket, filled in automatically. |
| `EGRESS_REDIS_HOST` | Egress | - | Private address of the Redis service shared with LiveKit. |
| `EGRESS_REDIS_PORT` | Egress | - | Redis port from the Redis service, filled in automatically. |
| `EGRESS_S3_ENDPOINT` | Egress | - | Endpoint of the recordings bucket. |
| `LIVEKIT_API_SECRET` | Egress | (secret) | Same API secret as the LiveKit service, referenced automatically. |
| `EGRESS_S3_ACCESS_KEY` | Egress | - | Access key ID of the recordings bucket, filled in automatically. |
| `EGRESS_REDIS_PASSWORD` | Egress | (secret) | Redis password from the Redis service, filled in automatically. |
| `EGRESS_REDIS_USERNAME` | Egress | (secret) | Redis user from the Redis service, filled in automatically. |
| `PORT` | LiveKit | 7880 | Port for signalling and WebSocket connections; the Railway domain points here. |
| `LIVEKIT_API_KEY` | LiveKit | (secret) | Generated API key your apps use when creating access tokens. |
| `LIVEKIT_LOG_LEVEL` | LiveKit | info | How much the media server logs. |
| `LIVEKIT_API_SECRET` | LiveKit | (secret) | Generated secret paired with the API key to sign tokens. Keep it private. |
| `LIVEKIT_REDIS_HOST` | LiveKit | - | Private address of the Redis service, used to coordinate rooms. |
| `LIVEKIT_REDIS_PORT` | LiveKit | - | Redis port from the Redis service, filled in automatically. |
| `LIVEKIT_REDIS_PASSWORD` | LiveKit | (secret) | Redis password from the Redis service, filled in automatically. |
| `LIVEKIT_REDIS_USERNAME` | LiveKit | (secret) | Redis user from the Redis service, filled in automatically. |
| `REDISHOST` | Redis | - | Data panel alias, not read by the server |
| `REDISPORT` | Redis | 6379 | Data panel alias, not read by the server |
| `REDISUSER` | Redis | default | Data panel alias, not read by the server |
| `REDIS_URL` | Redis | - | Private connection string |
| `REDISPASSWORD` | Redis | (secret) | Data panel alias, not read by the server |
| `REDIS_PASSWORD` | Redis | (secret) | Auth password, read by the server |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 7881
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/livekit-webrtc-server)
