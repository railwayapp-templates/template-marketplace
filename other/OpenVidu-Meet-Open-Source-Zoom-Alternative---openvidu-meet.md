# Deploy OpenVidu Meet | Open Source Zoom Alternative on Railway

Video calls with rooms, chat and recording, ready to use with no code

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openvidu-meet)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openvidu-meet?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=openvidu-meet)

[OpenVidu Meet](https://openvidu.io/) is a self-hosted video calling app, an open source alternative to Zoom and Google Meet. Create a room, share the link, and people join from a browser with no account or install. It has screen sharing, chat, recording and a REST API for adding calls to your own product.

Five services and a bucket. **Meet** is the app and API. **LiveKit** carries the audio and video. **Egress** makes recordings. **MongoDB** and **Redis** hold rooms and state. Recordings go to the bucket.

- **Calls run over TCP, through one port.** Railway has no inbound UDP, which is what video calls normally use, and it's why video servers rarely work here. This template sends all media through a TCP proxy and sets up the address for you. Upstream's server doesn't work this way, so the template uses stock LiveKit.
- **Recording works on first deploy.** Storage is already connected to the bucket, and files can be played or downloaded from the Meet console.
- **Nothing is open to strangers.** The admin password and API key are generated for your deploy, and creating rooms requires one of them.
- **Sized for a small team.** All five services together use about 410 MB at idle.

**What to expect from TCP.** It suits small meetings on normal connections. In testing, a two-person call ran at 720p and a four-person call at 360p per tile, both with no lost packets, on one good connection. Larger meetings and poor connections haven't been tested. On a poor connection a lost packet holds up everything behind it, so video stutters more than it would over UDP. Networks that only allow ports 80 and 443 can't connect, because the media port is a high-numbered one chosen by Railway. Some corporate and guest networks are like this.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.10.2-alpine` | Database |
| MongoDB | `mongo:8.0.32` | Database |
| Meet | `openvidu/openvidu-meet:3.9.0` | Web service |
| Egress | [two-workspaces/openvidu-meet](https://github.com/two-workspaces/openvidu-meet) (root: /egress) | Worker |
| LiveKit | [two-workspaces/openvidu-meet](https://github.com/two-workspaces/openvidu-meet) (root: /livekit) | TCP service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | MongoDB root password, set on first boot |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | MongoDB root user, created on first boot |
| `PORT` | Meet | 6080 | Port Meet listens on |
| `LIVEKIT_URL` | Meet | - | Media server URL that browsers connect to |
| `SERVER_PORT` | Meet | 6080 | Port Meet listens on |
| `MEET_BASE_URL` | Meet | - | Public URL used in room and recording links |
| `MEET_BASE_PATH` | Meet | / | Serve Meet at the root of its domain |
| `MEET_MONGO_URI` | Meet | - | Database connection |
| `MEET_S3_BUCKET` | Meet | - | Bucket name |
| `LIVEKIT_API_KEY` | Meet | (secret) | Must match the media server |
| `MEET_AWS_REGION` | Meet | - | Bucket region |
| `MEET_REDIS_HOST` | Meet | - | Redis host |
| `MEET_REDIS_PORT` | Meet | 6379 | Redis port |
| `LIVEKIT_API_SECRET` | Meet | (secret) | Must match the media server |
| `MEET_COOKIE_SECURE` | Meet | true | Railway serves the domain over HTTPS |
| `MEET_S3_ACCESS_KEY` | Meet | - | Bucket access key |
| `MEET_S3_SECRET_KEY` | Meet | (secret) | Bucket secret key |
| `LIVEKIT_URL_PRIVATE` | Meet | - | Media server URL over the private network |
| `MEET_REDIS_PASSWORD` | Meet | (secret) | Redis password |
| `MEET_INITIAL_API_KEY` | Meet | (secret) | REST API key, used on first boot only |
| `MEET_BLOB_STORAGE_MODE` | Meet | s3 | Store recordings in the bucket |
| `MEET_INITIAL_ADMIN_USER` | Meet | (secret) | First admin's username, used on first boot only |
| `MEET_S3_SERVICE_ENDPOINT` | Meet | - | Bucket endpoint |
| `MEET_INITIAL_ADMIN_PASSWORD` | Meet | (secret) | First admin's password, used on first boot only |
| `MEET_S3_WITH_PATH_STYLE_ACCESS` | Meet | true | Address the bucket by path |
| `S3_BUCKET` | Egress | - | Bucket name |
| `S3_REGION` | Egress | - | Bucket region |
| `REDIS_HOST` | Egress | - | Redis host |
| `REDIS_PORT` | Egress | 6379 | Redis port |
| `S3_ENDPOINT` | Egress | - | Bucket endpoint |
| `S3_ACCESS_KEY` | Egress | - | Bucket access key |
| `S3_SECRET_KEY` | Egress | (secret) | Bucket secret key |
| `LIVEKIT_WS_URL` | Egress | - | Media server that recordings join |
| `REDIS_PASSWORD` | Egress | (secret) | Redis password |
| `LIVEKIT_API_KEY` | Egress | (secret) | Must match the media server |
| `LIVEKIT_API_SECRET` | Egress | (secret) | Must match the media server |
| `PORT` | LiveKit | 7880 | Port for signalling and the health check |
| `LIVEKIT_API_KEY` | LiveKit | (secret) | Key Meet and Egress sign requests with |
| `MEDIA_REDIS_HOST` | LiveKit | - | Redis host |
| `MEDIA_REDIS_PORT` | LiveKit | 6379 | Redis port |
| `MEET_WEBHOOK_URL` | LiveKit | - | Tells Meet when rooms and recordings change |
| `LIVEKIT_API_SECRET` | LiveKit | (secret) | Secret Meet and Egress sign requests with |
| `MEDIA_REDIS_PASSWORD` | LiveKit | (secret) | Redis password |

## Configuration

- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save '' --appendonly no"`
- **Start command:** `docker-entrypoint.sh mongod --bind_ip_all --ipv6 --wiredTigerCacheSizeGB 0.25`
- **Volume:** `/data/db`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/`
- **TCP Proxies:** 7881

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/openvidu-meet)
