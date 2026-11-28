# Deploy Conduit | (Just Updated) Matrix Homeserver, Self-Hosted Chat Server, Signups Locked, Admin Preset on Railway

Conduit Matrix homeserver (Rust), token-gated signup, admin preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/conduit-or-just-updated-matrix-homeserve)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the server name is the service's own public domain, signups are locked behind a generated registration token, and the administrator account is created from a generated password at first boot. Conduit is an open-source, self-hosted Matrix homeserver written in Rust: private chat, rooms and bridges for your own team or your own agents, speaking the standard Matrix client API.

This template runs one service, **conduit** (the homeserver on one public domain, with a volume at `/var/lib/matrix-conduit` holding the RocksDB database), so accounts, rooms, messages and keys survive redeploys.

**Locked down from boot.** Upstream ships with open registration: anyone who finds the domain can create accounts on it. This template always sets `CONDUIT_REGISTRATION_TOKEN` and the wrapper refuses to start without one, so a new account needs the token. The first account registered on a Conduit server becomes its administrator, and nothing creates it for you; the wrapper registers the administrator `admin` with the generated `ADMIN_PASSWORD` through the token flow the moment the server answers, so it exists before anyone else can sign up. A redeploy finds it and logs `already exists`. The wrapper also binds Railway's injected `PORT`, which upstream ignores (it listens on 6167), so the healthcheck reaches the server. `CONDUIT_SERVER_NAME` is set to the generated domain: a Matrix server name is permanent once the first event is stored, so attach a custom domain before you invite people, or set the variable to it on the first deploy.

**Using it.** Point any Matrix client (Element, FluffyChat, a bot SDK) at `https://YOUR_DOMAIN`, sign in as `admin` with `ADMIN_PASSWORD`, and give other people `CONDUIT_REGISTRATION_TOKEN` to create their accounts. The server publishes `/.well-known/matrix/client` and `/.well-known/matrix/server`, so federation with other homeservers works on port 443 with no extra port. Federation is on by default; set `CONDUIT_ALLOW_FEDERATION` to `false` to run an isolated server. Upstream is Conduit v0.10.16; the project is in beta, so keep backups of the volume.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `conduit` service; also the Matrix server name)
- Private URL: `http://conduit.railway.internal:8080`
- Credentials: the variables `ADMIN_PASSWORD` and `CONDUIT_REGISTRATION_TOKEN` on the `conduit` service; the administrator's user name is `admin` (add an `ADMIN_USERNAME` variable to change it before the first boot)
- Auth: `POST /_matrix/client/v3/login` with `{"type":"m.login.password","identifier":{"type":"m.id.user","user":"admin"},"password":"$ADMIN_PASSWORD"}` returns `{"access_token"}`; send it as `Authorization: Bearer $TOKEN`. A write without a token answers `401 M_MISSING_TOKEN` and with a wrong token `401 M_UNKNOWN_TOKEN`. New accounts register through the `m.login.registration_token` flow with `CONDUIT_REGISTRATION_TOKEN`; a wrong token answers `401 M_FORBIDDEN`.
- Health: `GET /_matrix/client/versions` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| conduit | `ghcr.io/bon5co/conduit-railway:0.10.16@sha256:c2a33ea04342eb2a705a3b00cfd401c871613103574ee34e376e150f5b003b3f` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |
| `CONDUIT_REGISTRATION_TOKEN` | (secret) |

## Configuration

- **Healthcheck:** `/_matrix/client/versions`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/matrix-conduit`

**Category:** Other

[View on Railway →](https://railway.com/deploy/conduit-or-just-updated-matrix-homeserve)
