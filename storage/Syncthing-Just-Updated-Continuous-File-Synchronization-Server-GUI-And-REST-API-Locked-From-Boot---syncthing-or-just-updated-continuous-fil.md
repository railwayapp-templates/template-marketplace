# Deploy Syncthing | (Just Updated) Continuous File Synchronization Server, GUI And REST API Locked From Boot on Railway

Syncthing file synchronization server with REST API, web GUI and volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/syncthing-or-just-updated-continuous-fil)

## About

**Built for an LLM agent to deploy and use.** The deploy form has nothing to fill in: the web GUI login and the REST API key are generated, the GUI is locked behind a login from the first boot, and the device identity, configuration and synced files survive redeploys on a volume. Syncthing is open-source continuous file synchronization between devices, with a web GUI and a REST API.

This template runs one service from the upstream Syncthing image (version 2.1.7), pinned by digest. Everything Syncthing keeps (device key and certificate, configuration, index database and the default `Sync` folder) lives on one volume mounted at `/var/syncthing`. Railway mounts a volume owned by root while Syncthing runs as an unprivileged user, so the start command fixes the ownership of the volume first.

**No open GUI.** A stock Syncthing starts with no GUI login, which on a public domain would hand the whole instance to the first visitor. The start command sets the GUI login (user `admin`) from the generated `SYNCTHING_GUI_PASSWORD` on every boot, and fixes the REST API key to the generated `SYNCTHING_API_KEY`, so both stay the same across redeploys. There is no account registration in Syncthing: the one login is the one generated for you.

**What the template fixes for Railway.** The web GUI and REST API listen on Railway's injected `PORT`, which is also the port the healthcheck dials.

**Connecting other devices.** The sync listener (port 22000) is not published, because Railway cannot share one service between an HTTP healthcheck and a TCP proxy. This instance reaches your other devices outbound through Syncthing's global discovery and public relays; add the device ID shown in the GUI on the other side. Direct inbound connections to this service are not available.

**Using it.** Open the service domain, sign in as `admin` with `SYNCTHING_GUI_PASSWORD` (read it from the `syncthing` service variables), then add devices and folders. For an agent, use the REST API with the API key as in the contract below.

### Agent contract

- Public URL: `SYNCTHING_PUBLIC_URL` on the `syncthing` service (the generated https address of the service)
- Private URL: `http://syncthing.railway.internal:8080`
- Credentials: the variables `SYNCTHING_API_KEY` (REST API) and `SYNCTHING_GUI_PASSWORD` (web GUI, user `admin`) on the `syncthing` service
- Auth: REST calls send the header `X-API-Key` with the value of `SYNCTHING_API_KEY`; HTTP Basic is not accepted on `/rest`. The web GUI signs in with `POST /rest/noauth/auth/password` and a JSON body holding `username` `admin` and `password` from `SYNCTHING_GUI_PASSWORD`, which answers `204` and sets a session cookie; a wrong login answers `403`. A request with no key or a wrong one answers `403`, so `write without key: 403`.
- Health: `GET /rest/noauth/health` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| syncthing | `ghcr.io/syncthing/syncthing:2.1.7@sha256:2b71da7c0d0a91a6ae5285ad079226fecc0a365d08b27720e1f7037b018f7546` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SYNCTHING_API_KEY` | (secret) |
| `SYNCTHING_GUI_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'echo ZXhwb3J0IEhPTUU9L3Zhci9zeW5jdGhpbmcgU1RIT01FRElSPS92YXIvc3luY3RoaW5nL2NvbmZpZyBTVEdVSUFERFJFU1M9Ils6Ol06JHtQT1JUOi04MDgwfSIgU1RHVUlBUElLRVk9IiRTWU5DVEhJTkdfQVBJX0tFWSIKIyB0aGUgdm9sdW1lIGlzIG1vdW50ZWQgb3duZWQgYnkgcm9vdDsgdGhlIGFwcCBydW5zIGFzIDEwMDA6MTAwMApjaG93biAxMDAwOjEwMDAgIiRIT01FIgojIGZpcnN0IGJvb3QgY3JlYXRlcyB0aGUga2V5LCBjZXJ0aWZpY2F0ZSBhbmQgY29uZmlnOyBldmVyeSBib290IChyZSlzZXRzIHRoZSBHVUkgbG9naW4gZnJvbSB0aGUgdmFyaWFibGUKcHJpbnRmICVzICIkU1lOQ1RISU5HX0dVSV9QQVNTV09SRCIgfCBzdS1leGVjIDEwMDA6MTAwMCBlbnYgSE9NRT0iJEhPTUUiIC9iaW4vc3luY3RoaW5nIGdlbmVyYXRlIC0taG9tZT0iJFNUSE9NRURJUiIgLS1ndWktdXNlcj1hZG1pbiAtLWd1aS1wYXNzd29yZD0tCmVjaG8gInN5bmN0aGluZzogZGF0YSBvd25lcj0kKHN0YXQgLWMgJXU6JWcgIiRIT01FIikgZ3VpPSRTVEdVSUFERFJFU1MiCmV4ZWMgL2Jpbi9lbnRyeXBvaW50LnNoIC9iaW4vc3luY3RoaW5n | base64 -d > /tmp/boot.sh; exec sh /tmp/boot.sh'`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/syncthing`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/syncthing-or-just-updated-continuous-fil)
