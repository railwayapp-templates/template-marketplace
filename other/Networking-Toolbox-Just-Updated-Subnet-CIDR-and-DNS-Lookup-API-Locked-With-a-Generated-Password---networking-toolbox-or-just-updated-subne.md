# Deploy Networking Toolbox | (Just Updated) Subnet, CIDR and DNS Lookup API, Locked With a Generated Password on Railway

Networking Toolbox, subnet, CIDR and DNS lookup API, password-locked

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/networking-toolbox-or-just-updated-subne)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the whole app sits behind a generated password, Railway's port is bound, and nothing needs a volume. Networking Toolbox is an open-source collection of subnet, CIDR, IP address and DNS tools with a JSON API and server-side diagnostics (DNS lookups, TLS, HTTP, RDAP, BGP, mail checks), so an agent can calculate a subnet plan or resolve a record with one request.

This template runs one service, **networking-toolbox** (the web app and its JSON API on one public domain). It is stateless: every calculation is computed per request and nothing is written to disk, so there is no volume and a redeploy loses nothing.

**Locked down from boot.** Upstream ships with no authentication at all, and its diagnostics endpoints make outbound DNS, HTTP and TLS requests for whoever asks, so a public deploy would be an open probing proxy running from your Railway project. This template puts an nginx gateway in front of the app: every path except `/health` requires HTTP Basic auth with user `admin` and the password in `TOOLBOX_PASSWORD`, a 32-character value generated per deploy. The wrapper refuses to start without a password of at least 16 alphanumeric characters. The app itself listens on loopback only, and nginx binds Railway's injected `PORT`. Upstream is Networking Toolbox v1.6.0.

**Using it.** Open `https://YOUR_DOMAIN`, sign in as `admin` with `TOOLBOX_PASSWORD` (a browser prompts for it), and use the tools. Hand the password only to people who should have access.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `networking-toolbox` service; the JSON API is under `/api`)
- Private URL: `http://networking-toolbox.railway.internal:8080`
- Credentials: the variable `TOOLBOX_PASSWORD` on the `networking-toolbox` service; the user name is always `admin`
- Auth: HTTP Basic, `curl -u "admin:$TOOLBOX_PASSWORD"`. Without credentials, or with a wrong password, every path except `/health` answers `401`. `GET /api` lists the endpoints; calculators are `POST /api/CATEGORY/TOOL` with a JSON body, and diagnostics are `POST /api/internal/diagnostics/NAME`.
- Health: `GET /health` returns 200 (no credentials needed)

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| networking-toolbox | `ghcr.io/bon5co/networking-toolbox-railway:1.6.0@sha256:830dc48195a493cc4b1dae643b98db98bddd9f089fcd7d51869dc6b9355dc04f` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `TOOLBOX_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/networking-toolbox-or-just-updated-subne)
