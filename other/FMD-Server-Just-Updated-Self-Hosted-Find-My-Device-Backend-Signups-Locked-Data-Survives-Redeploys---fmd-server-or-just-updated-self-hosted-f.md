# Deploy FMD Server | (Just Updated) Self-Hosted Find My Device Backend, Signups Locked, Data Survives Redeploys on Railway

FMD Server, self-hosted Find My Device backend, token-gated signup

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fmd-server-or-just-updated-self-hosted-f)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: signups are locked behind a generated registration token, the server binds Railway's port, and the database sits on a volume. FMD Server is the open-source, self-hosted server for FMD (Find My Device), the app that locates, rings, locks and wipes your own Android phone without handing its location to a third party. The server stores only client-side-encrypted location points, pictures and commands.

This template runs one service, **fmd-server** (the server and its web client on one public domain, with a volume at `/var/lib/fmd-server/db` holding the SQLite database), so accounts, saved locations and pending commands survive redeploys.

**Locked down from boot.** Upstream ships with open registration: with an empty registration token, anyone who finds the domain can create accounts and store data on your server. This template always sets `FMD_REGISTRATIONTOKEN` and the wrapper refuses to start without one, so a new account needs the token. The server has no administrator account: each user registers from the FMD app or the web client with the token, and the password never reaches the server in a form it can read (the client sends a hash and an encrypted master key). The wrapper also binds Railway's injected `PORT`, which upstream ignores (it listens on 8080 from its own config), and fixes the root-owned volume: the server runs as uid 1000 with a private database directory, so the entrypoint takes ownership of the mount as root and then drops privileges. The log prints the owner before and after.

**Using it.** Open `https://YOUR_DOMAIN` for the web client, or enter that URL as the server in the FMD app, and register with `FMD_REGISTRATIONTOKEN`. Hand the token only to people who should have an account. TLS is terminated by Railway, so the server's own TLS listener is off. Upstream is FMD Server v0.17.1; the Prometheus metrics endpoint listens on loopback only and is not exposed.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `fmd-server` service; the REST API is under `/api/v2`)
- Private URL: `http://fmd-server.railway.internal:8080`
- Credentials: the variable `FMD_REGISTRATIONTOKEN` on the `fmd-server` service; accounts have no server-side password, each client chooses its own username and password hash
- Auth: `POST /api/v2/account/register` with `{"username","salt64","passwordHash64","protoVersion":2,"encMasterKey64","registrationToken":"$FMD_REGISTRATIONTOKEN"}` returns `{"accessToken"}`; `POST /api/v2/account/login` with `{"username","passwordHash64","sessionDurationSeconds"}` returns a new one. Send it as `Authorization: Bearer $TOKEN`. A write with a wrong token answers `401`, and a request with no `Authorization` header answers `400`. A registration with a wrong token answers `401` and a login with a wrong hash answers `403`.
- Health: `GET /version` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| fmd-server | `ghcr.io/bon5co/fmd-server-railway:0.17.1@sha256:8455e736dbb7094686ba0300977a53b53d9c1ed4eb9b518b4c30290a99814b0e` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `FMD_REGISTRATIONTOKEN` | (secret) |

## Configuration

- **Healthcheck:** `/version`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/fmd-server/db`

**Category:** Other

[View on Railway →](https://railway.com/deploy/fmd-server-or-just-updated-self-hosted-f)
