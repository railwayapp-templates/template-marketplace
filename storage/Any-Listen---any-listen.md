# Deploy Any Listen on Railway

Self-hosted music player with a web UI and extension support

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/any-listen)

## About

[Any Listen](https://github.com/any-listen/any-listen) is a self-hosted music player with a web interface, playlists and an extension store.

This template runs `lyswhut/any-listen-web-server` with one volume at `/server/data`. The login password is generated: open the service Variables tab and read `LOGIN_PWD`. Upload or copy your music into `/server/data/music`; that folder is allowed for the player (`ALLOW_PUBLIC_DIR`). Settings and playlists are stored in the same volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Any Listen | `lyswhut/any-listen-web-server:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `LOGIN_PWD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/server/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/any-listen)
