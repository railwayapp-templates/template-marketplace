# Deploy Moodist Ambient Sound Mixer on Railway

Static ambient sound mixer for focus, served publicly with no stored data

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/moodist-ambient-sound-mixer)

## About

Moodist is an open-source ambient sound mixer. You can layer 84 curated sounds into custom soundscapes. It also includes binaural beats, a Pomodoro timer, a breathing exercise, a todo list and a notepad.

This template runs the official Moodist v3.1.1 image, pinned by digest, as one public Railway service with a `/` health check. This template serves a static site that anyone with the URL can use. It has no login, because it has no accounts and stores no data on the server. Presets, todos and notes are saved only in each visitor's browser.

### Deploy and open

1. Deploy the template on Railway.
2. Wait for the health check on the root path to pass.
3. Open the generated public domain in your browser.
4. Pick sounds, adjust volumes and save mixes as presets in your browser.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| moodist | `ghcr.io/remvze/moodist:v3.1.1@sha256:44367c9ca0f1ec93a28dd3715ad39fa8e69e25cb64931ab655f86954c2ee4b93` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Railway routes traffic to. The image serves on 8080 and ignores this value, so keep it 8080. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/moodist-ambient-sound-mixer)
