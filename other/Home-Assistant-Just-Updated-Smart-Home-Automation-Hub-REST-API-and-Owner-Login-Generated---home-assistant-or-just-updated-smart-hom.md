# Deploy Home Assistant | (Just Updated) Smart Home Automation Hub, REST API and Owner Login Generated on Railway

Home Assistant smart home hub with REST API, owner login preset

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/home-assistant-or-just-updated-smart-hom)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the owner password is generated, the owner account is created at first boot before the public listener exists, and the whole configuration sits on a volume. Home Assistant is the open-source smart home automation hub: it connects thousands of devices and services, runs automations, and exposes every entity through a REST and WebSocket API.

This template runs one service, **homeassistant**, the upstream Home Assistant 2026.11.2 image (pinned by digest) through a thin wrapper, with a volume at `/config` that holds the configuration, the user database, the recorder database and every integration's state, so everything survives redeploys. The server listens on Railway's injected `PORT`, and the healthcheck is `GET /auth/providers`.

**What the wrapper fixes.** A fresh upstream Home Assistant sits in onboarding: the first visitor to the public URL creates the owner account, so a deploy form left empty hands the instance to whoever finds the URL first. The wrapper completes onboarding through Home Assistant's own API on loopback only, as the owner `admin` with the generated `HASS_ADMIN_PASSWORD`, stops that instance, and only then starts Home Assistant on the public port. It also writes the listen port and reverse-proxy trust into `/config/.storage/http` on every boot: without that, Home Assistant ignores Railway's `PORT`, and answers 400 to every request that Railway's edge forwards.

**Using it.** Sign in to the web interface as `admin` with `HASS_ADMIN_PASSWORD`, or call the REST API with a token obtained through the login flow shown below. Keep `HASS_ADMIN_PASSWORD` stable: it is only used at the first boot to create the owner, and later changes do not rename or re-password that user (change it in Home Assistant's profile page instead). Devices on your home network are not reachable from Railway; use cloud integrations, MQTT, webhooks or a VPN.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `homeassistant` service)
- Private URL: `http://homeassistant.railway.internal:8080`
- Credentials: the variable `HASS_ADMIN_PASSWORD` on the `homeassistant` service is the password of the owner `admin`; add a `HASS_ADMIN_USERNAME` variable before the first deploy to use another owner name
- Auth: sign in through `POST /auth/login_flow` and `POST /auth/token`, then send `Authorization: Bearer ACCESS_TOKEN` on every API call. A write with no token answers 401, a write with a wrong token answers 401, and the onboarding sign-up route answers 404 (the owner already exists).
- Health: `GET /auth/providers` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| homeassistant | `ghcr.io/bon5co/homeassistant-railway:2026.11.2@sha256:d62a72e801a57864ab9eac844ef3f2e6fe355028d0e268337975f0b79c6bbda3` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `HASS_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/auth/providers`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/home-assistant-or-just-updated-smart-hom)
