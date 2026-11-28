# Deploy Portainer CE | (Just Updated) Container Management Server, Admin Login And API Locked From Boot on Railway

Portainer CE container management server with API, admin login and volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/portainer-ce-or-just-updated-container-m)

## About

**Built for an LLM agent to deploy and use.** The deploy form has nothing to fill in: the administrator login is generated and created before the server listens, so no stranger can claim the instance, and Portainer's database, settings and users survive redeploys on a volume. Portainer is an open-source container management UI and HTTP API for Docker, Swarm, Kubernetes and Edge hosts.

This template runs one service from the upstream Portainer CE image (version 2.45.3, the alpine variant), pinned by digest. Everything Portainer keeps (database, users, settings, certificates) lives on one volume mounted at `/data`.

**No claimable instance.** A stock Portainer starts with no administrator, waits for the first visitor to choose a password, and locks itself after five minutes. On a public domain that hands the instance to whoever arrives first, or leaves it stuck on the "timed out" screen. The start command creates the `admin` user from the generated `PORTAINER_ADMIN_PASSWORD` before the server listens. On a redeploy Portainer finds the administrator already there and keeps it, so the login is the same every time. There is no self-service sign-up.

**What the template fixes for Railway.** The web UI and API listen on Railway's injected `PORT`, which is also the port the healthcheck dials (`/api/status`, answered without a login). The upstream image has no shell, so the alpine tag is used to let the start command run.

**What Portainer manages here.** Railway does not give a service a Docker socket, so this Portainer has no local environment and cannot manage Railway itself. It manages your other hosts: add an environment in the UI or the API and connect a Portainer Agent or an Edge Agent running on the Docker, Swarm or Kubernetes host. The Edge tunnel port (8000) is not published, because Railway cannot share one service between an HTTP healthcheck and a TCP proxy.

**Using it.** Open the service domain, sign in as `admin` with `PORTAINER_ADMIN_PASSWORD` (read it from the `portainer` service variables). For an agent, sign in over the API, mint an access token and send it as `X-API-Key` as in the contract below.

### Agent contract

- Public URL: `PORTAINER_PUBLIC_URL` on the `portainer` service (the generated https address of the service)
- Private URL: `http://portainer.railway.internal:8080`
- Credentials: the variable `PORTAINER_ADMIN_PASSWORD` on the `portainer` service (user `admin`); an API access token is minted from it, there is no fixed API key variable
- Auth: `POST /api/auth` with a JSON body holding `username` `admin` and `password` returns a `jwt`; send it as the header `Authorization` with the value `Bearer` plus a space and the token. Mint a long-lived token with `POST /api/users/1/tokens` (body: `password` and `description`) and send the returned `rawAPIKey` as the header `X-API-Key`. A request with no key or a wrong one answers `401`, so `write without key: 401`; a wrong login answers `422`. Public sign-up is closed: `public signup: 401`, and the first-visitor admin setup answers `409` because the administrator already exists.
- Health: `GET /api/status` returns 200 (no login needed)

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| portainer | `portainer/portainer-ce:2.45.3-alpine@sha256:3d2e116d0aab38f13ee2b893e4fd931e69a09574eee0b597711a68d76754cce1` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PORTAINER_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'echo IyB0aGUgYWRtaW5pc3RyYXRvciBpcyBjcmVhdGVkIGZyb20gdGhlIHZhcmlhYmxlIGJlZm9yZSB0aGUgc2VydmVyIGxpc3RlbnM7IG9uIGEgcmVkZXBsb3kgUG9ydGFpbmVyIHNraXBzIHRoZSBmbGFnCnVtYXNrIDA3NwpwcmludGYgJXMgIiRQT1JUQUlORVJfQURNSU5fUEFTU1dPUkQiID4gL3RtcC9hZG1pbi1wYXNzd29yZAplY2hvICJwb3J0YWluZXI6IGRhdGEgb3duZXI9JChzdGF0IC1jICV1OiVnIC9kYXRhKSBodHRwPToke1BPUlQ6LTgwODB9IgpleGVjIC9wb3J0YWluZXIgLS1kYXRhIC9kYXRhIC0tYmluZCAiOiR7UE9SVDotODA4MH0iIC0taHR0cC1lbmFibGVkIC0tYWRtaW4tcGFzc3dvcmQtZmlsZSAvdG1wL2FkbWluLXBhc3N3b3Jk | base64 -d > /tmp/boot.sh; exec sh /tmp/boot.sh'`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/portainer-ce-or-just-updated-container-m)
