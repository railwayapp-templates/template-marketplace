# Deploy radicale-template on Railway

Lightweight CalDAV/CardDAV server for calendars and contacts, with web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/radicale-template)

## About

This template deploys **Radicale 3.9.0** — the lightweight CalDAV/CardDAV server (calendars + contacts) — as a single hardened container on Railway with one persistent volume and zero required deploy-form prompts.

After deploying, open the service's **Variables** tab: the admin password is already generated per-deploy in `ADMIN_PASSWORD`. Log in at the web UI (your Railway domain, path `/.web`) as user `admin`, create your first calendar or address book, and connect your devices.

One-click deploy button:

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/radicale-template)

Intro before the required sections: Radicale syncs calendars and contacts to phones and laptops over open CalDAV/CardDAV protocols. This template runs the hardened, digest-pinned image of Radicale 3.9.0, renders its config at boot from the runtime port, seeds a bcrypt-protected htpasswd file on first boot only, and stores everything in the `/data` volume.

Hosting Radicale yourself means your calendars and contacts live in plain, standard files on **your** volume — no vendor lock-in, no third-party sync service reading your data. The template provisions:

- **One service** — Radicale 3.9.0 (non-root at runtime, Railway terminates TLS at the edge).
- **One volume** mounted at `/data` — collections, and the htpasswd users file, all persist across deploys and restarts.
- **Zero required variables** — `ADMIN_PASSWORD` is pre-filled with a per-deploy generated secret; nothing to type at deploy time.
- Auth is HTTP basic over bcrypt (htpasswd), and every user only sees their own collections.

Rough sizing: Radicale idles under ~50 MB RAM; a personal calendar library is a few MB. The default volume size is far more than a personal account ever needs.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| radicale | [lNamelessl/radicale-railway-template](https://github.com/lNamelessl/radicale-railway-template) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/radicale-template)
