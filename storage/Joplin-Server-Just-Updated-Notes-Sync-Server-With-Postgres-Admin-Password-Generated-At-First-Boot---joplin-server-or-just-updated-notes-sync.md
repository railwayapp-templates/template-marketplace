# Deploy Joplin Server | (Just Updated) Notes Sync Server With Postgres, Admin Password Generated At First Boot on Railway

Joplin Server note sync server with Postgres, REST API and volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/joplin-server-or-just-updated-notes-sync)

## About

**Built for an LLM agent to deploy and use.** The deploy form has nothing to fill in: the admin password is generated, public sign-up is closed, notes and attachments live in a Postgres database on a volume, and a redeploy keeps them. Joplin Server is the open-source sync server for the Joplin note-taking apps (desktop, mobile and terminal), with a REST API, a web admin and optional note sharing.

This template runs two services: `joplin`, the upstream Joplin Server image (version 3.7.5) pinned by digest, and `postgres`, a private Postgres 17 database with its volume mounted at `/var/lib/postgresql`. Joplin Server keeps notes, attachments and users in that database, so the `joplin` service needs no volume of its own.

**No default login.** A stock Joplin Server creates its admin as `admin@localhost` with the password `admin`, which on a public domain is a login anyone knows. The upstream create migration reads `DEFAULT_ADMIN_PASSWORD`, so here the generated secret is the admin password from the very first start; the `admin` password is never valid. `SIGNUP_ENABLED` is `false`, so a visitor cannot register an account. `DEFAULT_ADMIN_PASSWORD` only seeds the admin on first boot: if you change the password in the web admin later, the variable no longer matches it.

**What the template fixes for Railway.** The server listens on Railway's injected `PORT`, and `APP_BASE_URL` is the service's own https address, which Joplin needs because it answers `404 Invalid origin` to any request whose host is not that address. For the same reason the template has no HTTP healthcheck: Railway's probe sends the host `healthcheck.railway.app`, which Joplin refuses, so a healthcheck would fail a server that is serving normally. The start command waits for Postgres before the first migration.

**Using it.** Open the service domain and sign in as `admin@localhost` with `DEFAULT_ADMIN_PASSWORD` (read it from the `joplin` service variables). In a Joplin app choose Joplin Server (self-hosted) as the sync target, enter the service URL and the same login. You can add your own user in the admin and change the admin e-mail and password there. For an agent, use the REST API as in the contract below.

### Agent contract

- Public URL: `APP_BASE_URL` on the `joplin` service (the generated https address of the service)
- Private URL: `http://joplin.railway.internal:8080`
- Credentials: the variable `DEFAULT_ADMIN_PASSWORD` on the `joplin` service is the password of the user `admin@localhost` (the user name is not a template variable); `POSTGRES_PASSWORD` is the database password (the `postgres` service is private)
- Auth: `POST /api/sessions` with a JSON body holding `email` and `password` returns a session id; send it on every other call in the header `X-API-AUTH`. A wrong login answers `403`, and a request with no session or a wrong one answers `403`, so `write without key: 403`
- Health: `GET /api/ping` returns 200 (a Railway healthcheck cannot be used, see above)

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:17` | Database |
| joplin | `joplin/server:3.7.5@sha256:2bf372c0eac43a3bd47440b7b3044feefe3423eb33649a836eb8d9499934b3b3` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `POSTGRES_PASSWORD` | joplin | (secret) |
| `DEFAULT_ADMIN_PASSWORD` | joplin | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'echo ZXhwb3J0IEFQUF9QT1JUPSIke1BPUlQ6LTgwODB9IiBEQl9DTElFTlQ9cGcgUE9TVEdSRVNfVVNFUj1wb3N0Z3JlcyBQT1NUR1JFU19EQVRBQkFTRT1wb3N0Z3JlcyBQT1NUR1JFU19QT1JUPTU0MzIgU0lHTlVQX0VOQUJMRUQ9ZmFsc2UKIyB0aGUgZGF0YWJhc2Ugc2VydmljZSBhbmQgdGhpcyBvbmUgc3RhcnQgdG9nZXRoZXI7IHdhaXQgZm9yIFBvc3RncmVzIGluc3RlYWQgb2YgY3Jhc2gtbG9vcGluZyBpbnRvIHRoZSBmaXJzdCBtaWdyYXRpb24Kbj0wOyB1bnRpbCAoZWNobyA+ICIvZGV2L3RjcC8kUE9TVEdSRVNfSE9TVC8kUE9TVEdSRVNfUE9SVCIpIDI+L2Rldi9udWxsOyBkbyBuPSQoKG4rMSkpOyBbICIkbiIgLWxlIDkwIF0gfHwgYnJlYWs7IHNsZWVwIDI7IGRvbmUKZWNobyAiam9wbGluOiBwb3N0Z3Jlcz0kUE9TVEdSRVNfSE9TVDokUE9TVEdSRVNfUE9SVCBwb3J0PSRBUFBfUE9SVCBiYXNlPSRBUFBfQkFTRV9VUkwiCmV4ZWMgdGluaSAtLSB5YXJuIHN0YXJ0LXByb2Q= | base64 -d > /tmp/boot.sh; exec bash /tmp/boot.sh'`
- **Networking:** Public domain with automatic HTTPS

**Category:** Storage

[View on Railway →](https://railway.com/deploy/joplin-server-or-just-updated-notes-sync)
