# Deploy UniFi Network | (Just Updated) Ubiquiti Controller, Admin Preset, API Ready, Data Survives Redeploys on Railway

UniFi Network Application controller on MongoDB, admin account preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/unifi-network-or-just-updated-ubiquiti-c)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the controller's administrator password and the MongoDB passwords are generated at deploy time, the setup wizard is completed before the web interface opens, and the controller database lives on a volume. UniFi Network Application is Ubiquiti's controller for UniFi access points, switches and gateways: a self-hosted UniFi Controller with sites, networks, WiFi settings, clients and statistics, and a REST API that the web interface itself uses.

This template runs two services: **unifi** (the UniFi Network Application 10.6.109 from the LinuxServer.io image, with a volume at `/config` for the site data, backups and settings) and **mongo** (MongoDB 8.0 with a volume at `/data/db`). The controller listens for HTTPS only on port 8443 with a self-signed certificate, which Railway's edge cannot reach, so an nginx gateway inside the unifi container publishes it on the public domain over Railway's own certificate.

**Ready from boot.** A stock UniFi controller serves an open setup wizard, and the first visitor to the URL becomes its owner. This template creates the administrator `admin` with the generated `UNIFI_ADMIN_PASSWORD` and marks the controller installed before the gateway opens, so no one can claim it. If the bootstrap fails the gateway stays closed and the deploy logs say why. MongoDB credentials are generated and shared between the two services by reference.

**Using it.** Sign in at the public URL as `admin`, or `POST /api/login` for a session cookie and an `X-Csrf-Token` header, then call the controller API under `/api/s/default/`. Data survives redeploys of either service.

**Device adoption: read this first.** UniFi devices report to the controller on TCP port 8080, which this template publishes through a Railway TCP proxy (the proxy host and port are shown in the unifi service's networking tab). Railway gives that proxy a random public port, so point a device at it with `set-inform http://PROXY_HOST:PROXY_PORT/inform` and set the controller's Inform Host override to the same host and port, or devices fall back to the internal address after adoption. Railway has no UDP, so L2 discovery on UDP 10001, STUN on 3478 and the speed test port are unavailable. This template is for managing the controller and its API, labs and remote sites that you can set-inform by hand; it is not a drop-in for a controller on the same LAN as your devices.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `unifi` service)
- Private URL: `http://unifi.railway.internal:3000`
- Credentials: the variable `UNIFI_ADMIN_PASSWORD` on the `unifi` service; the username is `admin`, fixed in the image
- Auth: `POST /api/login` with a JSON body `{"username","password"}` returns a session cookie and an `X-Csrf-Token` header; send the cookie on every call and the token on writes. A write without a session answers `401` and a wrong password answers `400`.
- Health: `GET /status` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| unifi | `ghcr.io/bon5co/unifi-railway:10.6.109@sha256:bb56ca351c25cedfe9df150044b7b7f902558c795871355cd09243c56d932a39` | TCP service |
| mongo | `ghcr.io/bon5co/unifi-railway-mongo:8.0@sha256:96bba0b3311f5d9db0cfc71f8332d15b981101848e297780e156a68719c0c3d8` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `UNIFI_ADMIN_PASSWORD` | unifi | (secret) |
| `MONGO_INITDB_ROOT_PASSWORD` | mongo | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 8080
- **Volume:** `/config`
- **Volume:** `/data/db`

**Category:** Other

[View on Railway →](https://railway.com/deploy/unifi-network-or-just-updated-ubiquiti-c)
