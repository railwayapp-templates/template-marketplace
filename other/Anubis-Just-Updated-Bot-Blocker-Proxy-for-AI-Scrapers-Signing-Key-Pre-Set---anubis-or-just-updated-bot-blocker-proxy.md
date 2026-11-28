# Deploy Anubis | (Just Updated) Bot Blocker Proxy for AI Scrapers, Signing Key Pre-Set on Railway

Anubis proof-of-work bot filter proxy, blocks AI scrapers, signing key set

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/anubis-or-just-updated-bot-blocker-proxy)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no field to fill: `ED25519_PRIVATE_KEY_HEX`, the key Anubis signs its challenge cookies with, is generated for you, and the `TARGET` variable already points at a demo `origin` service so the whole path works the moment the deploy finishes. Anubis, the open-source proof-of-work bot filter from Techaro, sits in front of a website and makes browser-like clients solve a small hash puzzle before they reach it, which prices out AI scrapers and crawlers. The contract below lists every address, variable name and one script that shows a plain API client passing straight through while a browser-like client gets the challenge.

Anubis here is the official `ghcr.io/techarohq/anubis` image, version 1.28.2, pinned by digest, wrapped in a thin image that sets `BIND` to Railway's port, so it needs no start command and no entrypoint.

Anubis is a reverse proxy. Every request to the public domain reaches Anubis first; it applies its bot policy and forwards allowed requests to the address in `TARGET`. Clients with a browser User-Agent (anything containing `Mozilla`) are served a proof-of-work page and receive a signed cookie once they solve it. Other clients, such as `curl` and API libraries, are proxied straight through under the default policy, so an API behind Anubis keeps working for programs.

This template ships two services. `anubis` is the filter on the public domain. `origin` is a small demo web server (`traefik/whoami`, pinned by digest) that echoes the request it receives, including the `X-Anubis-Action` and `X-Real-Ip` headers Anubis adds, so you can see the filter working. To protect your own site, edit `TARGET` on the `anubis` service to the private address of your service, for example `http://my-app.railway.internal:3000`, redeploy, then delete the `origin` service.

`ED25519_PRIVATE_KEY_HEX` is generated once per deploy of the template and stays the same across redeploys, so cookies Anubis has issued remain valid after a restart. Anubis keeps no other state, so this template has no volume. `PUBLIC_URL` is set to the service's own public domain, which lets challenge redirects return to the right host.

To use your own bot policy, point `POLICY_FNAME` at a policy file you add to the image, as described in the Anubis documentation. The default policy ships inside the image.

### Agent contract

- Public URL: `https://$RAILWAY_PUBLIC_DOMAIN` (the `anubis` service's generated domain)
- Private URL: `http://anubis.railway.internal:8080`
- Credentials: none to present. The variable `ED25519_PRIVATE_KEY_HEX` is the server's cookie-signing key, not a client credential; `TARGET` is the upstream address Anubis proxies to
- Auth: no header or login. Anubis decides per request from the User-Agent and its policy: a non-browser client is allowed and proxied, a browser-like client (User-Agent containing `Mozilla`) receives the challenge page
- Health: there is no health endpoint on the public port, and the deploy has no healthcheck. Readiness is `GET /` returning 200 from the proxied `origin` (the body begins `Hostname:`); Anubis metrics are served on port 9090 on the private network only
- Policy: the response header `X-Anubis-Action` seen by the upstream is `ALLOW` for requests that passed

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| origin | `traefik/whoami@sha256:c4717a8d1f0134a7444e24f881160e033991f23027c6c5a9a3f8fd22e70d1d44` | Worker |
| anubis | `ghcr.io/bon5co/anubis-railway:1.28.2@sha256:4bf278c4dad70509b3f903034bae92c9c13100bfcf89417ec7187436166a2c79` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/anubis-or-just-updated-bot-blocker-proxy)
