# Deploy Tela | (Just Updated) Markdown Team Wiki With Built-In MCP Server And REST API, Admin Generated on Railway

Tela markdown team wiki with built-in MCP server, REST API and Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tela-or-just-updated-markdown-team-wiki-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has nothing to fill in: the administrator password and the database password are generated, the administrator account is created at first boot, public signup is closed, and pages survive redeploys. Tela is an open-source markdown team wiki with a built-in MCP server, a REST API with an OpenAPI document, WebDAV, and PDF and slide-deck export.

This template runs six services from the upstream Tela images (version 0.11.3), each pinned by digest. **proxy** is the public front door on one domain and routes `/api` to the backend and everything else to the web interface. **frontend** is the web interface. **backend** is the Go server: pages, spaces, the REST API, the MCP server at `/api/mcp` and WebDAV at `/dav`. **postgres** (pgvector) holds every page on a volume. **gotenberg** renders PDF export and **deck** renders slide decks, both private.

**No default login.** The administrator is the username `admin`, created at first boot from the generated `TELA_ADMIN_PASSWORD` with the email `TELA_ADMIN_EMAIL` (admin at the proxy domain, already verified). Registration is closed, so nobody else can create an account.

**What the template fixes for Railway.** Services reach each other over Railway's private network, which is IPv6, so the web interface listens on both IPv4 and IPv6 and resolves names through Railway's own DNS. The proxy listens on Railway's injected `PORT`. The backend waits for Postgres before it starts. The public address is set from the proxy domain so exported links point at the right host.

**Using it.** Open the proxy domain, sign in as `admin` with `TELA_ADMIN_PASSWORD` (read it from the backend service variables), then create a space and start writing. For an agent, mint an API key under settings or with the call below and point an MCP client at `/api/mcp`.

### Agent contract

- Public URL: `https://RAILWAY_SERVICE_PROXY_URL` (the generated domain of the `proxy` service, also the part of `TELA_ADMIN_EMAIL` after the at sign)
- Private URL: `http://proxy.railway.internal:8080` (the backend itself is `http://backend.railway.internal:8080`)
- Credentials: the variable `TELA_ADMIN_PASSWORD` on the `backend` service
- Login name: the username `admin` (fixed) and the variable `TELA_ADMIN_EMAIL` on the `backend` service (a public identifier, not a secret)
- Auth: `POST /api/auth/login` with JSON `identifier` and `password` sets a session cookie; with that cookie `POST /api/api_keys` with `{"name":"agent","scope":"write"}` returns a key `tela_pat_...` once, in `api_key.key`. Every other `/api` call sends it as `Authorization: Bearer KEY`; the MCP server at `/api/mcp` takes the same key. A request with no key or a wrong one answers `401`.
- Health: `GET /api/health` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| backend | `ghcr.io/zcag/tela-backend:0.11.3@sha256:8665ef9e0dcaae0989d1413ae3690710c8bafeffed996628330f8c009e2b69de` | Worker |
| proxy | `ghcr.io/zcag/tela-proxy:0.11.3@sha256:679e2a95545b7817b3d24f3aa63cb4d83247f152964f41676a8b947d51ac9ee0` | Web service |
| deck | `ghcr.io/zcag/tela-deck:0.11.3@sha256:77d3d2532f64ecca582eb66b2d948fc171363286119f2e04918418a80a96da53` | Worker |
| gotenberg | `gotenberg/gotenberg:8.40.0@sha256:53073e798c8ef39ea2187e44cb67bab77894ea2509100b94c4fe3b461f7b2996` | Worker |
| postgres | `pgvector/pgvector:pg17@sha256:b513c48566e4777cd3370451400000c78eda6a08131d68f4c31d4a76f27bd8fd` | Database |
| frontend | `ghcr.io/zcag/tela-frontend:0.11.3@sha256:b81279c692f35b8194c79f2f7026fa6055982805b076e3512f22d68501e0432c` | Worker |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `TELA_ADMIN_PASSWORD` | backend | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'echo ZXhwb3J0IFRFTEFfQURNSU5fVVNFUk5BTUU9YWRtaW4KZXhwb3J0IFRFTEFfUkVHSVNUUkFUSU9OX09QRU49ZmFsc2UgVEVMQV9VUERBVEVfQ0hFQ0s9MApleHBvcnQgVEVMQV9HT1RFTkJFUkdfVVJMPWh0dHA6Ly9nb3RlbmJlcmcucmFpbHdheS5pbnRlcm5hbDozMDAwCmV4cG9ydCBURUxBX1BERl9SRU5ERVJfQkFTRV9VUkw9aHR0cDovL3Byb3h5LnJhaWx3YXkuaW50ZXJuYWw6ODA4MApleHBvcnQgVEVMQV9ERUNLX1VSTD1odHRwOi8vZGVjay5yYWlsd2F5LmludGVybmFsOjMzNDQKaT0wCnVudGlsIG5jIC16IC13IDIgcG9zdGdyZXMucmFpbHdheS5pbnRlcm5hbCA1NDMyIDI+L2Rldi9udWxsOyBkbwogIGk9JCgoaSsxKSk7IFsgIiRpIiAtZ3QgOTAgXSAmJiB7IGVjaG8gImJhY2tlbmQ6IHBvc3RncmVzIG5ldmVyIGFuc3dlcmVkIjsgYnJlYWs7IH0KICBzbGVlcCAyCmRvbmUKZWNobyAiYmFja2VuZDogcG9zdGdyZXMgcmVhY2hhYmxlIGFmdGVyICRpIHRyaWVzIgpleGVjIC90ZWxh | base64 -d > /tmp/boot.sh; exec sh /tmp/boot.sh'`
- **Start command:** `/bin/sh -c 'echo ZXhwb3J0IFRFTEFfU0lURV9BRERSRVNTPSI6JHtQT1JUOi04MDgwfSIKZXhwb3J0IFRFTEFfVVBTVFJFQU1fQkFDS0VORD1iYWNrZW5kLnJhaWx3YXkuaW50ZXJuYWw6ODA4MApleHBvcnQgVEVMQV9VUFNUUkVBTV9GUk9OVEVORD1mcm9udGVuZC5yYWlsd2F5LmludGVybmFsOjgwODAKZWNobyAicHJveHk6IGxpc3Rlbj0kVEVMQV9TSVRFX0FERFJFU1MiCmV4ZWMgY2FkZHkgcnVuIC0tY29uZmlnIC9ldGMvY2FkZHkvQ2FkZHlmaWxlIC0tYWRhcHRlciBjYWRkeWZpbGU= | base64 -d > /tmp/boot.sh; exec sh /tmp/boot.sh'`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'echo ZXhwb3J0IFBPUlQ9MzM0NApleGVjIG5vZGUgc2VydmVyLm1qcw== | base64 -d > /tmp/boot.sh; exec sh /tmp/boot.sh'`
- **Start command:** `/bin/sh -c 'echo ZXhwb3J0IFBPU1RHUkVTX1VTRVI9dGVsYSBQT1NUR1JFU19EQj10ZWxhCmV4ZWMgZG9ja2VyLWVudHJ5cG9pbnQuc2ggcG9zdGdyZXM= | base64 -d > /tmp/boot.sh; exec sh /tmp/boot.sh'`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'echo ZXhwb3J0IFRFTEFfQkFDS0VORD1iYWNrZW5kLnJhaWx3YXkuaW50ZXJuYWw6ODA4MApOUz0kKGF3ayAnL15uYW1lc2VydmVyL3twcmludCAkMjsgZXhpdH0nIC9ldGMvcmVzb2x2LmNvbmYpClsgLW4gIiROUyIgXSB8fCBOUz1mZDEyOjoxMApjYXNlICIkTlMiIGluICo6KikgTlM9IlskTlNdIjs7IGVzYWMKZXhwb3J0IFRFTEFfUkVTT0xWRVI9IiROUyIKVD0vZXRjL25naW54L3RlbXBsYXRlcy9kZWZhdWx0LmNvbmYudGVtcGxhdGUKc2VkIC1pICdzLyBpcHY2PW9mZi8vZzsgcy9eXCggKlwpbGlzdGVuIDgwOy9cMWxpc3RlbiA4MDgwO1xuXDFsaXN0ZW4gWzo6XTo4MDgwOy8nICIkVCIKZWNobyAiZnJvbnRlbmQ6IGxpc3Rlbj04MDgwIHJlc29sdmVyPSROUyIKZXhlYyAvZG9ja2VyLWVudHJ5cG9pbnQuc2ggbmdpbnggLWcgImRhZW1vbiBvZmY7Ig== | base64 -d > /tmp/boot.sh; exec sh /tmp/boot.sh'`

**Category:** Other

[View on Railway →](https://railway.com/deploy/tela-or-just-updated-markdown-team-wiki-)
