# Deploy GoToSocial on Railway

Lightweight ActivityPub server for your own Fediverse home

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gotosocial-1)

## About

GoToSocial is a lightweight, single-binary ActivityPub server: your
own home on the Fediverse, posting from any Mastodon-compatible app,
federating with Mastodon, Pleroma, Pixelfed, and the rest. Deploy it
on Railway in one click: one service, one SQLite database, one
volume, and a zero-field deploy form. The first admin account is
seeded automatically on first boot — log in with `admin` and the
generated password, then change it in the settings panel.

Hosting GoToSocial on Railway means a single Go service with its
SQLite database, media storage, and wazero cache on one persistent
volume at `/data`. The wrapper runs as root (the upstream image's
1000:1000 user cannot write Railway's root-owned volume), maps
Railway's injected PORT to GoToSocial's listen port at boot, derives
the instance domain from the Railway public domain, and seeds the
first admin via upstream's documented CLI flow before the server ever
starts. Railway terminates TLS at the edge; the app's plain HTTP
listener serves the web UI, the Mastodon API, and federation traffic.
Restarts and redeploys keep every account, post, and media file
through the volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gotosocial | [INAPP-Mobile/gotosocial](https://github.com/INAPP-Mobile/gotosocial) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `GTS_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Blogs · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/gotosocial-1)
