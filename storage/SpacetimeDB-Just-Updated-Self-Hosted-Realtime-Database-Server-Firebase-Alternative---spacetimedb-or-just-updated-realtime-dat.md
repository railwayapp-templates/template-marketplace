# Deploy SpacetimeDB | (Just Updated) Self-Hosted Realtime Database Server, Firebase Alternative on Railway

SpacetimeDB self-hosted realtime database server, data and logins persist

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/spacetimedb-or-just-updated-realtime-dat)

## About

SpacetimeDB is a self-hosted realtime database server with a built-in server runtime. Clients connect straight to the database, and your server-side logic (modules written in Rust, C# or TypeScript) runs inside it, so a real-time game, chat or collaborative app needs no separate backend.

This template runs a single SpacetimeDB service on the v2 release line, with the HTTP and WebSocket API on your Railway domain and a Railway volume holding both the database and the server's login-signing keys.

- **Logins survive a redeploy.** The stock image keeps the key that signs identity tokens in the container's home directory, outside any volume. After every redeploy the server generates a new key, and every token it issued before answers `Invalid token: InvalidSignature`. This template moves the keys and the database onto the volume, so identities, tokens and published modules carry across redeploys.
- **Reachable over HTTPS and WebSocket** on the generated Railway domain, with a health check on `/v1/ping`.
- **Rolling inside the v2 line.** The image is `ghcr.io/bon5co/spacetimedb-railway:v2`, built from the official `clockworklabs/spacetime` image. A weekly build picks up each new SpacetimeDB v2 release, so a redeploy stays on v2 and never jumps to a new major version underneath your modules.
- **Open by default.** Any client that can reach the URL can create an identity and publish a module. Keep the domain private if the database should not be public, or put your own authentication in front of it.

### Agent contract

- Public URL: `https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`; the HTTP API is under `/v1/` and clients also connect to it over WebSocket.
- Private URL: `http://spacetimedb.railway.internal:8080`
- Credentials: none are template variables (not template variables); every client mints its own identity token with `POST /v1/identity`, and the response carries `identity` and `token`.
- Auth: send `Authorization: Bearer TOKEN` (TOKEN is the minted token) on calls that act as an identity, such as `POST /v1/identity/websocket-token`. Publishing a module (`POST /v1/database?name=NAME` with the WebAssembly body) is open: a new name is claimed by whichever identity publishes it, and only that identity can update it afterwards.
- Health: `GET /v1/ping` returns 200.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| spacetimedb | `ghcr.io/bon5co/spacetimedb-railway:v2` | Web service |

## Configuration

- **Start command:** `/bin/sh -c 'set -e; export HOME=/data/home; D=/data/stdb; mkdir -p "$D" "$HOME"; echo "[railway] data-dir=$D keys=$HOME/.config/spacetime uid=$(id -u) writable=$(test -w /data && echo yes || echo no) port=$PORT"; exec spacetime start --listen-addr "0.0.0.0:$PORT" --data-dir "$D" --non-interactive'`
- **Healthcheck:** `/v1/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/spacetimedb-or-just-updated-realtime-dat)
