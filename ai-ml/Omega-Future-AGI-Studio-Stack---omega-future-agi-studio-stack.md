# Deploy Omega (Future AGI): Studio Stack on Railway

Future AGI Omega 1.8: one-click Studio, A2A Server and SSL Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/omega-future-agi-studio-stack)

## About

Omega is Future AGI's open-source agent framework for TypeScript and Python. Omega also runs LangGraph and CrewAI projects through its framework adapters, so this template is a self-hosted way to run those agent projects on your own Railway account instead of a managed hosting platform. This template deploys Omega 1.8.1 as four services: **Omega Studio** (the address you open, with automatic sign-in), **Studio Engine** (the real Studio UI, kept private behind it), a headless **Omega Server** (API with A2A support) and a **Postgres** run store. Run history stays durable in Postgres instead of living in a single SQLite file, and the server can be called from the stock LangGraph SDK, an A2A client or the Python `omega-client`.

The template starts four services. **Omega Studio** is the public address of the Studio UI: a small sign-in front door that signs you in on your first visit, so there is no token to copy. Behind it, **Studio Engine** is the real Omega Studio for running, inspecting, forking and approving agent runs; it has no public address. **Omega Server** is a headless API that your own code and other agents call, with its own token. **Postgres** is a private, SSL-protected run store in the `omega_studio` schema, shared so Studio and Server list, read, fork and cancel the same runs. Studio Engine and Omega Server each idle at about 0.35 GB RAM and Postgres at about 0.12 GB, as measured on Railway. The front door is a small Node proxy whose memory was not measured.

### Quickstart (about 2 minutes)

1. Wait until **Omega Studio**, **Studio Engine**, **Omega Server** and **Postgres** all show a green **Active** badge on the project canvas (about a minute).
2. Click **Omega Studio** and open its web address (shown under the service name, or in Settings, then Networking). You land in Studio already signed in. There is no token to copy and no prompt.
3. Open that address yourself, right after the deploy. The first browser to open it becomes the owner. Anyone else sees a page saying this Studio is private. To sign in from another browser or device, open the `OPEN_STUDIO_LINK` value from the **Omega Studio** Variables tab. Treat that link like a password.
4. Try the **Order router** sample first. It needs no model key. Its CRM step fails once on purpose, so press Retry.
5. For the **Support**, **Draft and review** and **Research team** samples, add ONE model key to the **Studio Engine** Variables: `OPENROUTER_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` or `GEMINI_API_KEY`. Railway redeploys the service and the samples pick the key up. Optionally set `OMEGA_SAMPLE_MODEL` (for example `openrouter:openai/gpt-4o-mini`) to pin a model.
6. Only if you want to call Omega from your own code: use the **Omega Server** service's own `OMEGA_SERVE_TOKEN` (see below). You can ignore this at first.

Without a model key, the three model-backed samples fail with a message naming the variables to set. Studio runs agent code, so the front door never leaves it open to everyone. Your sign-in survives restarts and redeploys.

### Check the headless Omega Server

Replace `YOUR-OMEGA-SERVER-DOMAIN` with the public domain of the **Omega Server** service and `YOUR_SERVER_OMEGA_SERVE_TOKEN` with that service's own `OMEGA_SERVE_TOKEN`. The health check needs no token:

```bash
curl https://YOUR-OMEGA-SERVER-DOMAIN/health
```

Then list the agents the server exposes. Every other route needs the bearer token:

```bash
curl -H "Authorization: Bearer YOUR_SERVER_OMEGA_SERVE_TOKEN" \
  https://YOUR-OMEGA-SERVER-DOMAIN/studio/v1/entries
```

Or connect with the Python client (`pip install omega-client`, Python 3.10+):

```python
from omega_client import connect

client = connect("https://YOUR-OMEGA-SERVER-DOMAIN", "YOUR_SERVER_OMEGA_SERVE_TOKEN")
print(client.entries())
```

### Use it with LangGraph, CrewAI and A2A

- **LangGraph SDK:** the server answers LangGraph-compatible routes at its root. Point the stock LangGraph SDK at the server's base URL (without `/studio/v1`); the SDK sends the token as `x-api-key`. The server's `/openapi.json` lists those routes and needs no token. See [Stream an Omega agent with the LangGraph SDK](https://docs.futureagi.com/docs/omega/deploy/frameworks/langgraph).
- **LangGraph and CrewAI projects:** Omega's docs describe adapters that run [LangGraph](https://docs.futureagi.com/docs/omega/deploy/frameworks/langgraph) and [CrewAI](https://docs.futureagi.com/docs/omega/deploy/frameworks/crewai) projects (the CrewAI adapter targets CrewAI 1.15.41). The template deploys Omega's stock sample project; it has not been tested with your own LangGraph or CrewAI project, so check the adapter docs for what your project needs.
- **A2A:** see [Use a deployment through A2A](https://docs.futureagi.com/docs/omega/deploy/a2a-endpoint).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Omega Server | `ghcr.io/future-agi/omega-server:1.8.1` | Web service |
| Omega Studio | `node:22-alpine` | Web service |
| Studio Engine | `ghcr.io/future-agi/omega-studio:1.8.1` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `OMEGA_SERVE_TOKEN` | Omega Server | (secret) |
| `GATE_SECRET` | Omega Studio | (secret) |
| `STUDIO_TOKEN` | Omega Studio | (secret) |
| `OMEGA_SERVE_TOKEN` | Studio Engine | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'exec node -- /app/packages/cli/dist/index.js serve --project /app/project --host 0.0.0.0 --port 4100 --store /data/server.sqlite --public-origin "https://$RAILWAY_PUBLIC_DOMAIN" --no-studio'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'echo H4sIABntJ2sC/5VZbXPbNhL+7l8BJ5mQrCVKcppcRm+Z1HUbX9zKEym9uXMdGyYhETXfAoC2VUX//XYB8E1W5ua+RCawWCyeXTy7i/R6ZJawFSWSr9IuT8lSZKkiYZaJIVERI0supCK3InuQTBCVkSxnqZ7J6YoRLvVKFhJYC7NG2VwVIc8ILVSWUMUDGsdr/6DXI/9hIiMhAxUhSwPOpE8uituYBwS03/OAjdoauJIsXhKp6FqSXPB7qph/EGQp2BQplZMJEexrwQVzHfx2vJGdTZlqTsJnPReIdQ62NqbNSC2xlM3ZpcQZO3Ux+7SAyZwKyc5S5eYiC5iUPkvvfT337Rtx3vb7fadDBv1K4+cLWJSyB/L503lrzXzx+eez2TUMV7KL2cfT33GPp2JmCrdwSun56cmn08WO+K/vF6fXdqYl/fH03/tEcdjK8SVxD6t9DmslhyDkkQ1BRVnMfCZEJlynaVmHNDemaUgq7VSwEtEQ4KxNeOTKHcDA1lp4Mpt9PDsFI50MQ+F6BT6vzP/j/flnnDMO8wPBYPZDQgPXkRE9fv0GUDe7e36RhzDpGjVdVNO9HzieH/IVkwoChj3WHj85f3/22/UvZ+enO/A0JhCgHuikvSCmPIFzjA5iiDP7BQuXNJZsdKDEGnGqh/UxpZLzdRq4tUY8NQmoCiLiMoB2e3CwLNJA8SwlCRV3J0aDC1MHpKFPiQJ2IcTsA9qTu5ALrdwYCChsAO2gEJLfs6FeQLawHcg+CK7YLzxmO8YAcErwdOX+jJcszR5cz9NuIU0Td70fZEUckjRTRNJ7ZmzUtjMxBCuYnwCQwBRa07Y+Hvvq0g65tSfTLniEk/1ULJdM+MBCiWvNoZ7XIev9c7dgIawXTBUiJY9+zNKVishkMiHr8uPlyzJaFE9g0Zwu2enXgsbuI+iF9VtkpgUwmiUdTWzIWRL5h7y/OCMPHBQh6ansDugPuI6SiNEQKBGDPM3gCNkdB/pqCBnuAoakMYRpuNZzELFAfYrT2K/BiKj8icEFES7ckCYkFI5tjwozvtlS+kCsUSb431Sv1ve2iQP1gTCFkv8Cq13HaCaOh0gg7L4EwmXuPzwfNCcuoKvvrkaiadKJPlJtEhJD21Kv3LEMSGO1oA+GPiuDDTolwxCyzARxjTAQqSLZEhf5Mo+BDJyR45kdS4XcEK7yOeSNx9nSdSbmwMYoTqakj6fTMuZ0/Q7h5QF1PFhaMRg0BDk5IoMaCk0wTw+2rdG1d3xb0e/iuqKsmxcb8/d28mKjVW1H5IKqaNIbkQ+QoGZpvB6ROd5MCJY5TdgcbuPknD6OyG/0sft+xSavBq9fvYEEcjNq0AGXFxCWM8icuzFik6BfiLgE8J3jXfavGhGB8wmDoAk1Fs6vpwsHoXBz891z0Dflh0bZj1QS66DRODe8eelIFnSXDDihm2Qhc67MupTec03WqPk78iEwbykfZkGRwF1wEEyL5k+z2eL6n3OE0i3P7nobILrNPRUkmsRZoKPeh0iMvn2DcOJLt+d++Xb5/OWVpyY9XyG5R55njj66IUdwgBtcLWBmEvmC5TEFz/e+PO918OZEQM2ZWJcTc4VpIy3iGGY71YY5uDEFhx1VIxJuQhAdOc8VeFvfoa1z5OIu75yXzhH+MQT93mirCRT4c7Pdeq43+jNt+RYJB5d1sNBRBfwqrmIG9JiFa+DQRyWo8TgIGf7+ANC6pfTs9i8WKJ9KLMXcDQFSThUA21XrnDlD4ihQ0UN/jkgQYeGiJoVadt8CQTsBDSLWxRUii1E4zboIB7hxa/fG2NhsS6rFtBi6N+ND8B9uQFDxdAzhRdva7RhiNrnn7CHP4KZb0ybPHngI1yJkWPV19UeHpxyJsSuBfNlk8Gw61jhMX2z073bcM9/GpeDUMQIEoK1B/NkSNA8Hb/LH3sB/TeRaKpZ0C96RNJVdKC/5cpTADdNbDV/9KFgC32LF0+Hg+D7Sxeoop2EIZDvskwHOB1kMdfDz4+PjZ2AEbgY24M/0RrNl7UIgtAcqwg8m4nevKGSkXScBto0roqGNLh0aBCxXXaiNM7QDbwpxuE4Yau1Yoceu3Y2FXahUoG7VYlj/yn0yUWbuXIuRcbDm45BBHcN2F8JfTpNFosZFxXodsspEl+G2DpvrMRdPj6eTQLzTJlFRTM3f5yqkciOjWQgsjVX0t+PpUqYZ98f9PtY3+8McrjBPHV3sVORnQtbJ7hxdhsBekPHntuOJeXqnExKFKiaCM5XNDgyZ8CQuZu7Zxenv17bYPT/7/SMBSuH0Nmae3zC+lXp7SIe9OpuhEGSfkIF72edPZydZkmcpwy5CL9UJ6Q3WO1hql6tIuxYc2cE2Jq/6xxoTuH1dk20BkTo3dUjJWkNk+/9x7xt7tBC049uDxlxNXj/2X4Hef0EDudKg4i7j6Hi6iKiq+kuNNtREWDEKvorUuAci43x6kuVrMr6d7sIMF25K6Iqa3jTRRVSrR7SdIxZlnyiPH+jaH/fyqSkQtLOxRgdcTD2DbRhQexlwh+1Cp+mpw7LghnS2k34xJttOaW1Q4z6yYDGoGSp37kFuAFg1T+V0rCwpMQTM2q1x1RCXCJ6pZi/+tHdHN2D3jgLKJwvby3Ol69nvBT8YZulWG7PKsM23QHfq1wD0XMM87TXrmQ6khSyTWuYPe2ckCnR08VypMKGRfi8IGl41Iah9u0Ma17pdBI7OlP+XdNplJLLPHtqgOTCRuRy9v+g9lYHgufo/U2VdjVaB4CGfNu4jUnA1OTp4eoc1r0VPicsWRXVAm+MUeUm/2Fdj1bMhSOtD8vlC8ztm3g7BtKuHdP4Fyn8Lu5hicNgoDDuan4clPXdsfyOHe3MbpC+3EBXBVwgbmb3prhCtbFfV9vID1A+woof0/acuU3rcVnFlAdly2ZXtePBeglJTBZ0Ao+oYABD3+6IuRlseubyC7iQF97v7JWCvy6tO7bhG33FobH+aoFpWVUjWjoX5nOf68nslQ9inqahI76Q2y+wDolABO7apdwMNuZHy80JGMOK1JCFgULDhGkOAkUHZNtH2yEYRdD+Z7TIdCPa3TsX/xqgEvWNuRVeK4PLL6OoHiP0UCjf38otzdeQ5PZ89sqBsy5/4TWLDAyVMN8/gqq0rF+5spOgKK5mx2Qt4h7gJeQcEpDebPMOR5HJwBT8OfAx1FMDfBKyaPNu5/FA+WqOnTrmNBaE3Rgsvv0yvfphWsaY9+U6L1C1CSxBgTTSuCWwKtnpgAZp8pBeVe5S11C4G5jkCCqonElAlr/aNlyvrcrA6RyXSoiRdB1ak9FR4x5I6HG7Xip3rUYPD/hrD8FMjmA09NVaYysH8W+QmHvGdaCci8fLgaqtrDkZ5TdLDLlFk67LeqBPla6xynDmWWIgHFhi6x0AW7OLj4v1EsCWIRlWj8XqK+XM3dUrF45hIq6jMoDrL6ucfq4VJcru2Lzk+gQRbyAIfs8HtdzBXpPoFiCQ8LRRrlh22V/pq7nmRY7uAb8imbNbAFPlKwPERGl0wyyy4Y8oAXGG1v0Sxsg2cLHr2uc5U6PrBWeFVT4GK3erFupEKnLf2mbrTzhlNZyF5mBedmxebOl9sifmCXLElHxaLC2i7Bn8K3driMv3Eg2vx8aY/gp+xBgRU2UxiH+hw6gh429O7HFXb1IKX/Go7JE9H8eXmatvY0warqxURB2ew4tcPV7AIEwb+2o29Sl5DXqrQHjMAY1lnkDaDDd/KPcG96xUjaAb3SLcEm9ERc+hdUxf/NwEifDislpRvr3G2cm/0szZBxiNmAQQygVb0xQYXYsLNQT2jCYyAczOotnkKw7aqnbzY2L+2N2jAfwGOWUfhChoAAA== | base64 -d | gunzip > /tmp/gate.js && exec node /tmp/gate.js'`
- **Healthcheck:** `/healthz`
- **Volume:** `/data`
- **Start command:** `sh -c 'exec node -- /app/packages/cli/dist/index.js serve --project /app/project --host 0.0.0.0 --port 4110 --store /data/studio.sqlite --public-origin "https://$PUBLIC_DOMAIN" --studio'`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/omega-future-agi-studio-stack)
