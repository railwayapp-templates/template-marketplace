# Deploy OpenResty Manager | (Just Updated) Nginx Reverse Proxy Manager with WAF, Admin Login Pre-Set on Railway

OpenResty Manager nginx reverse proxy panel with WAF and REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openresty-manager-or-just-updated-nginx-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields. OpenResty Manager, the open-source nginx/OpenResty reverse-proxy control panel (sites, upstreams, TLS certificates with ACME, a web application firewall, access control lists, HTTP flood protection and a REST API), starts with its admin password already replaced by a generated one, so nobody can log in with the upstream default.

This is the official `uusec/openresty-manager` image, version 2.4.6, pinned by digest. People use it as a Nginx Proxy Manager alternative: a web panel in front of OpenResty that publishes internal services under their own domains, with certificates and basic attack filtering.

This template runs one service from a wrapper image. Upstream ships a fixed login (`admin` / `#Passw0rd`) and a web terminal behind it, serves HTTPS only, on port 34567 with a self-signed certificate, and scatters its state over three directories. The wrapper starts the panel on loopback only, replaces the default password with `ADMIN_PASSWORD` through the panel's own API, and only then opens the public listener, so there is no moment at which the default login is reachable from the internet. A small front proxy serves the panel over plain HTTP on Railway's injected `PORT` (Railway terminates TLS at its edge) and answers `401` for an API call that carries no token, where upstream answers `400`. A volume at `/data` holds the database, the JWT key, certificates and the generated proxy configuration, so a redeploy keeps every site, upstream and certificate.

The password is set once, on first boot. If you change it in the web UI afterwards, the new password stays; changing the `ADMIN_PASSWORD` variable later does not override it. The admin user name is `admin`. The proxy ports of the managed OpenResty (80 and 443) are not exposed by Railway's HTTP domain; the panel, its API and its configuration editor are what this template publishes.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the panel and the REST API share it)
- Private URL: `http://openresty-manager.railway.internal:8080`
- Credentials: `ADMIN_PASSWORD` (generated, 32 characters); the user name is `admin`
- Auth: `POST /api/v1/login` with `{"username":"admin","password":"..."}` returns `{"token":"..."}`; send it as `Authorization: Bearer TOKEN` on every `/api/v1/admin/*` call. A call with no token returns 401, a wrong token returns 401
- Health: `GET /` returns 200 without authentication (the panel's web UI)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openresty-manager | `ghcr.io/bon5co/openresty-manager-railway:latest@sha256:06a8ed57a8f7916e9ad97678ed258a9f0d045a1f5035af1377f8968237f40359` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/openresty-manager-or-just-updated-nginx-)
