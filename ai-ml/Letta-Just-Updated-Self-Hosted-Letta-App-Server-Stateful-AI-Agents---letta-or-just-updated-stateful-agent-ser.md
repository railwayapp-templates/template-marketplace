# Deploy Letta | (Just Updated) Self Hosted Letta App Server, Stateful AI Agents on Railway

Self hosted Letta App Server with token auth and an OpenAI compatible API.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/letta-or-just-updated-stateful-agent-ser)

## About

Letta is the open source platform for stateful AI agents, agents that keep their memory between conversations and run tools on their own computer. The Letta App Server is the always-on service that hosts those agents: your application connects to it over one WebSocket (through the Letta Agent SDK) or through an OpenAI-compatible HTTP API, and the agents' state stays on a volume you own. This template deploys the self hosted Letta App Server on the 0.34 line, with a mandatory access token and the state on a persistent volume. The deploy form has no required fields.

Letta changed what it ships. The old Python Letta server (REST API on port 8283, a bundled PostgreSQL, a server password) is end of life, and the `letta/letta` image now contains Letta Code, whose server is the App Server: `letta server`, one bidirectional WebSocket at `/ws`, an OpenAI-compatible API at `/v1`, readiness at `/readyz`, and agent state in `/root/.letta`. This template deploys that product as a single service, `ghcr.io/bon5co/letta-railway:0.34`, built from the official image and rebuilt weekly, so it follows each 0.34 release and never crosses to a new minor line on its own (for a 0.x project the minor is the breaking line).

Two things are different from a plain `docker run`. **The App Server gives agents shell and filesystem access on its host**, so an open one is a remote shell: this template generates a 48 character token, the container refuses to start without one, and the server runs with capability-token authentication, so both `/ws` and `/v1` need `Authorization: Bearer TOKEN`. And **Railway allows one volume per service**, while the App Server wants two places (`/root/.letta` for agent state, `/workspace` for the files the agents work in): the volume is mounted at `/root/.letta` and `/workspace` is a link to `/root/.letta/workspace`, so both survive a redeploy. Agents need a model provider: add `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` (both are optional variables, empty by default) and redeploy.

### Agent contract

- Public URL: `https://$RAILWAY_PUBLIC_DOMAIN`; WebSocket at `wss://$RAILWAY_PUBLIC_DOMAIN/ws`, OpenAI-compatible API under `/v1`
- Private URL: `http://letta.railway.internal:8080`
- Credentials: the variable `LETTA_APP_SERVER_TOKEN` on the `letta` service
- Auth: `Authorization: Bearer TOKEN` on every `/v1` request and on the `/ws` upgrade. The Letta Agent SDK takes it as `authToken` with `backend: "remote"` and the public URL
- Health: `GET /readyz` returns 200 and the body `ok`, without credentials
- State: agent state and the agents' workspace are on the volume at `/root/.letta` (`/workspace` links into it); use `/workspace` as the session `cwd`
- Refusals: a chat request with no token is refused, `write without key: 401`; so are the model list and the WebSocket upgrade, and with the token the upgrade is accepted with `101`

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| letta | `ghcr.io/bon5co/letta-railway:0.34` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `OPENAI_API_KEY` | (secret) | Optional. Model provider key the agents use; set at least one provider key to run agents |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Model provider key the agents use; set at least one provider key to run agents |
| `LETTA_APP_SERVER_TOKEN` | (secret) | - |

## Configuration

- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.letta`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/letta-or-just-updated-stateful-agent-ser)
