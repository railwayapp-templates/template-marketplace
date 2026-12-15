# Deploy Pinry | Self-Hosted Pinterest Alternative on Railway

Save, tag and share images and links on your own visual board

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pinry-or-self-hosted-pinterest-alternati)

## About

Pinry is an open-source (BSD-2) tiling image board, a self-hosted Pinterest alternative. Save images and web pages from any URL or upload, tag them, sort them into boards and browse everything in a clean masonry grid. It ships with a browser bookmarklet and a REST API, and runs as one lightweight container.

This template runs the official `getpinry/pinry` image as one service with nginx and gunicorn inside, on SQLite. One Railway volume at `/data` stores the database, uploaded images, thumbnails and the auto-generated Django secret key, so pins survive redeploys and image updates. No external database is needed.

Two settings that normally live in a config file are exposed as Railway variables. On every boot, a small start command writes them into `/data/local_settings.py`, so you can change them from the Variables tab with no shell access:

- `PINRY_ALLOW_NEW_REGISTRATIONS`: open or close the Register button.
- `PINRY_PUBLIC`: make the board public or login-only.

**First steps after deploy**
1. Open the generated `*.up.railway.app` URL and click **Register** to create your account.
2. Set `PINRY_ALLOW_NEW_REGISTRATIONS` to `False` and redeploy, so strangers cannot sign up.
3. Optional: set `PINRY_PUBLIC` to `False` for a private board.
4. Install the bookmarklet from your profile menu to pin images from any site.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Pinry | `getpinry/pinry:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 80 | Port the built-in nginx listens on. Keep 80. |
| `PINRY_PUBLIC` | True | True = anyone can browse pins without logging in. False = private board, login required. Python style: True or False. |
| `PINRY_ALLOW_NEW_REGISTRATIONS` | True | True = the Register button is open (needed to create your first account). After you sign up, set to False and redeploy to close sign-ups. |

## Configuration

- **Start command:** `/bin/bash -c 'bash /pinry/docker/scripts/bootstrap.sh && sed -i -e "s/^ALLOW_NEW_REGISTRATIONS = .*/ALLOW_NEW_REGISTRATIONS = ${PINRY_ALLOW_NEW_REGISTRATIONS:-True}/" -e "s/^PUBLIC = .*/PUBLIC = ${PINRY_PUBLIC:-True}/" /data/local_settings.py && exec bash /pinry/docker/scripts/start.sh'`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/pinry-or-self-hosted-pinterest-alternati)
