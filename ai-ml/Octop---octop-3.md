# Deploy Octop on Railway

Private Octop AI assistant: persistent agents, memory and cron.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/octop-3)

## About

For a self-hosted AI assistant dashboard on Railway with agents, memory and channel integrations, use [Octop](https://railway.com/deploy/octop-3). The template pins the official Octop 1.0.2 image and initializes an administrator with a generated password. SQLite state, workspaces and secrets persist under `/data/.octop`. Configure model and channel access inside your deployment; installed software alone does not supply external AI accounts or provider credits.

The template uses the official Octop 1.0.2 image pinned by digest. The `/data` Railway volume stores the SQLite control-plane database, agent workspaces and secrets under `/data/.octop`. A first administrator is initialized automatically. Open the generated HTTPS domain and log in with username `admin` and `OCTOP_DEFAULT_PASSWORD` from the Railway service variables. An existing account is preserved across restarts; editing the initial-password variable does not reset it.

No model API key is required to deploy or access the dashboard. Add your chosen LLM provider, model and key inside Octop, then create and configure your agents. Model usage is billed by the provider separately from Railway hosting. Optional Langfuse tracing is disabled by default.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Octop | `ghcr.io/tencentcloud/octop@sha256:c15e792f405a5b5aca8f3625adcc11f3421e13f6d01da7217ea18e6f0b98553f` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOME` | /data | Persistent runtime home. Keep /data so Octop data survives restarts. |
| `PORT` | 8088 | Railway HTTP port; keep 8088 to match OCTOP_PORT and the generated domain. |
| `OCTOP_HOME` | /data/.octop | Persistent SQLite, secrets, agents and workspaces directory. |
| `OCTOP_PORT` | 8088 | Octop HTTP listener port; keep 8088. |
| `OCTOP_BIND_HOST` | 0.0.0.0 | Listen on all container interfaces for Railway HTTPS routing. |
| `OCTOP_ADMIN_USERNAME` | (secret) | Initial administrator username. Used only when creating the first admin. |
| `OCTOP_DEFAULT_PASSWORD` | (secret) | Generated initial admin password. Sign in with this value; changing it later does not reset an existing account. |
| `LANGFUSE_TRACING_ENABLED` | false | Optional tracing is disabled by default; no Langfuse account is required. |
| `OCTOP_ADMIN_DISPLAY_NAME` | Admin | Display name for the first administrator. |

## Configuration

- **Start command:** `/bin/sh -c 'exec python3 -c '"'"'import base64;exec(base64.b64decode('"'"'"'"'"'"'"'"'aW1wb3J0IG9zLHNpZ25hbCxzdWJwcm9jZXNzLHN5cyx0aW1lCnN0b3BwaW5nPUZhbHNlCmRlZiBzdG9wKHNpZ251bSxmcmFtZSk6CiBnbG9iYWwgc3RvcHBpbmcKIHN0b3BwaW5nPVRydWUKc2lnbmFsLnNpZ25hbChzaWduYWwuU0lHVEVSTSxzdG9wKQpzaWduYWwuc2lnbmFsKHNpZ25hbC5TSUdJTlQsc3RvcCkKcD1zdWJwcm9jZXNzLlBvcGVuKFsnL3Vzci9sb2NhbC9iaW4vZG9ja2VyLWVudHJ5cG9pbnQuc2gnXSxzdGFydF9uZXdfc2Vzc2lvbj1UcnVlKQp3aGlsZSBwLnBvbGwoKSBpcyBOb25lIGFuZCBub3Qgc3RvcHBpbmc6dGltZS5zbGVlcCguMikKaWYgbm90IHN0b3BwaW5nOnN5cy5leGl0KHAucmV0dXJuY29kZSBvciAwKQpwcmludCgnT3BlcmF0b3Igc3RvcCByZXF1ZXN0ZWQ7IGNsb3NpbmcgT2N0b3AgYW5kIGl0cyBiYWNrZ3JvdW5kIHByb2Nlc3Nlcy4nLGZsdXNoPVRydWUpCnRyeTpvcy5raWxscGcocC5waWQsc2lnbmFsLlNJR1RFUk0pCmV4Y2VwdCBQcm9jZXNzTG9va3VwRXJyb3I6cGFzcwp0cnk6cC53YWl0KHRpbWVvdXQ9MTIpCmV4Y2VwdCBzdWJwcm9jZXNzLlRpbWVvdXRFeHBpcmVkOgogcHJpbnQoJ0hUVFAgc2VydmVyIGhhcyBkcmFpbmVkOyB0ZXJtaW5hdGluZyBsaW5nZXJpbmcgYmFja2dyb3VuZCB3b3JrZXJzLicsZmx1c2g9VHJ1ZSkKIHRyeTpvcy5raWxscGcocC5waWQsc2lnbmFsLlNJR0tJTEwpCiBleGNlcHQgUHJvY2Vzc0xvb2t1cEVycm9yOnBhc3MKIHAud2FpdCgpCnN5cy5leGl0KDApCg=='"'"'"'"'"'"'"'"'))'"'"''`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/octop-3)
