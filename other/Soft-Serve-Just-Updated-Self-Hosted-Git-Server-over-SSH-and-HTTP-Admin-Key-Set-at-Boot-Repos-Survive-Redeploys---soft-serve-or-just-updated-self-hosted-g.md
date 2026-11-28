# Deploy Soft Serve | (Just Updated) Self-Hosted Git Server over SSH and HTTP, Admin Key Set at Boot, Repos Survive Redeploys on Railway

Soft Serve self-hosted Git server over SSH and HTTP, admin key from boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/soft-serve-or-just-updated-self-hosted-g)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin key is derived from a generated secret, so nobody has to paste an SSH public key or open a setup page. Soft Serve is a self-hostable Git server from Charm: repositories are created and administered over SSH, and cloned and pushed over SSH or HTTP(S), with access tokens, collaborators and a terminal UI.

**Upstream status, stated plainly:** `charmbracelet/soft-serve` is archived and sunset by its maintainers, so it receives no further releases or security updates. This template pins the last release (0.12.4) by digest, closes anonymous access by default, and is meant for private or low-risk use. Pick it when you want a tiny Git server that an agent can bootstrap; pick an actively maintained forge (Gitea, Forgejo) when you need updates.

Soft Serve is a single Go binary. On Railway it runs as one service with a volume on `/soft-serve` holding the repositories, the SQLite database, the SSH host keys and the config, so redeploys keep your repos, your tokens and the same host key (no "host key changed" warning for clients).

**The admin account exists from the first boot.** Upstream reads its initial admin public key only while the database is empty. The wrapper derives an ed25519 key pair from the generated secret `SOFT_SERVE_ADMIN_SEED` (private seed = SHA-256 of the secret) and hands the public half to Soft Serve at boot. Anyone who can read the service variables can re-derive the private key with the recipe in the contract below; nobody else can.

**Closed by default.** Anonymous access is set to `no-access` and keyless SSH is off, so a fresh deploy exposes nothing without a credential: HTTP requests without a token answer `401`, SSH requires the admin key. To open it, set `SOFT_SERVE_ANON_ACCESS` (`read-only`, `read-write`) yourself.

**Two public endpoints.** SSH (administration and Git over SSH) is public over Railway's TCP proxy at `RAILWAY_TCP_PROXY_DOMAIN`:`RAILWAY_TCP_PROXY_PORT`. HTTP(S) Git is public on the service domain, targeting port 23232; HTTP authenticates with an access token created over SSH (`token create`), sent as the basic-auth username. The git:// daemon is bound to localhost only.

There is no HTTP healthcheck, deliberately: a service with a TCP proxy gets no injected `PORT`, and Railway's healthcheck then dials the SSH port. The restart policy is `ON_FAILURE`, and the entrypoint exits non-zero if neither `SOFT_SERVE_ADMIN_SEED` nor `SOFT_SERVE_INITIAL_ADMIN_KEYS` is set.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (HTTP Git, the generated domain of the `soft-serve` service); SSH: `RAILWAY_TCP_PROXY_DOMAIN` port `RAILWAY_TCP_PROXY_PORT` of the same service
- Private URL: `http://soft-serve.railway.internal:23232` (HTTP Git), `soft-serve.railway.internal:23231` (SSH)
- Credentials: the variable `SOFT_SERVE_ADMIN_SEED`, set on the `soft-serve` service; the admin SSH private key is derived from it, never stored. HTTP clients use an access token created with `ssh ... token create NAME`
- Auth: SSH with the derived admin key (`ssh -i KEY -p PORT HOST repo create NAME`); HTTP Git with the token as the basic-auth username and an empty password (`https://TOKEN@HOST/NAME.git`); anonymous access is off
- Health: no HTTP healthcheck; readiness is `ssh -i KEY -p PORT HOST info` returning the server banner, or `repo list` succeeding

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| soft-serve | `ghcr.io/bon5co/soft-serve-railway:0.12.4@sha256:ea554a0bcabc3b3de4ad09401a7ddf7fbc9d4a5f8f11e7993118129bd2fd6390` | TCP service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 23231
- **Volume:** `/soft-serve`

**Category:** Other

[View on Railway →](https://railway.com/deploy/soft-serve-or-just-updated-self-hosted-g)
