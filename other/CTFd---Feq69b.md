# Deploy CTFd on Railway

An open-source platform to run capture-the-flag events.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/Feq69b)

## About

CTFd is an open-source platform for running Capture The Flag (CTF) events. It provides a user-friendly web interface for administrators to create challenges and manage participants, and for players to submit flags and track their standings on a live scoreboard. It has been used to host some of the largest CTF events in the world.

This Railway template deploys the official CTFd Docker image as a single service, with SQLite and uploaded files stored on a persistent volume at /var/data, so your event survives redeploys. No external database or cache is required. CTFd is configured behind Railway's proxy and is reachable on a Railway-provided HTTPS domain immediately after deployment. The initial setup wizard runs on first launch to configure the event name, mode, and admin credentials. For larger or longer-running events, upgrading to an external MySQL and Redis backend is recommended.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ctfd | `ctfd/ctfd:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | Default port |
| `SECRET_KEY` | (secret) | Session signing key, generated at deploy. |
| `DATABASE_URL` | sqlite:////var/data/ctfd.db | SQLite database on the persistent volume, so data survives redeploys. |
| `REVERSE_PROXY` | true | Trust Railway's proxy headers so CTFd builds correct HTTPS URLs. |
| `UPLOAD_FOLDER` | /var/data/uploads | Challenge file uploads, stored on the persistent volume. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/Feq69b)
