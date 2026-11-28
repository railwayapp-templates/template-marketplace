# Deploy Bluesky PDS | (Just Updated) Self-Host AT Protocol Server, Nothing to Configure on Railway

Bluesky PDS self-hosted AT Protocol server, accounts and blobs on a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bluesky-pds-or-just-updated-self-host-at)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields. A Bluesky Personal Data Server (the AT Protocol server that stores your accounts, posts and media) comes up with a generated admin password, a volume that keeps every account across redeploys, and a public HTTPS address. The contract below lists every address, variable name and one script that creates an account and publishes a post.

Bluesky PDS here is the official `ghcr.io/bluesky-social/pds` image, version 0.4.5051, the open-source server that lets you host your own Bluesky or AT Protocol account instead of living on someone else's. It follows the same public protocol as bsky.social, so the app, feeds and other servers can read your account.

This template runs one service from a wrapper image pinned by digest. The wrapper makes the PDS listen on Railway's port, takes its hostname from the service's public domain, and keeps a stable PLC rotation key (the key that can recover your account identity), so nothing needs to be typed in. Accounts, repositories and uploaded blobs live on the volume mounted at `/pds`. The admin password `PDS_ADMIN_PASSWORD` and the token-signing secret `PDS_JWT_SECRET` are generated at deploy time. Account creation is invite-only; an agent mints invite codes through the admin API.

New handles default to subdomains of the server hostname (`NAME.YOUR-RAILWAY-DOMAIN`). A Railway domain has no wildcard DNS, so those subdomains do not resolve on their own; the account works on this server, but for handles that other servers and the Bluesky app can resolve, attach a custom domain and use handles on a domain you own (a `_atproto` TXT record or `/.well-known/atproto-did` on that domain).

Creating an account registers its DID with the public PLC directory, and the image announces the server to `bsky.network` so the relay can crawl it. That is the normal behaviour of every PDS.

### Agent contract

- Public URL: `PDS_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`)
- Private URL: `http://pds.railway.internal:8080` (also `PDS_PRIVATE_URL`)
- Credentials: `PDS_ADMIN_PASSWORD` (generated, 32 characters); account passwords are chosen by whoever creates the account
- Auth: admin calls use HTTP basic auth with user `admin` and password `$PDS_ADMIN_PASSWORD`; account calls use `Authorization: Bearer` followed by the `accessJwt` returned by `createSession`
- Health: `GET /xrpc/_health` returns 200 with `{"version":"0.4.5051"}`

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pds | `ghcr.io/bon5co/pds-railway:latest@sha256:d9e4926d45a59e5a44fe568c5e40947880c3b26b4db477439abdb355687373ff` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PDS_JWT_SECRET` | (secret) |
| `PDS_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/xrpc/_health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/pds`

**Category:** Other

[View on Railway →](https://railway.com/deploy/bluesky-pds-or-just-updated-self-host-at)
