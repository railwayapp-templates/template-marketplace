# Deploy Rackula | Server Rack Layout Designer on Railway

Plan and document server racks with real device images

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rackula)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rackula?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=rackula)

[Rackula](https://github.com/RackulaLives/Rackula) is a visual designer for server racks. Drag devices into a rack, see them with real front and rear images from the NetBox device-type library, and plan the layout before you move hardware. It works for a homelab shelf or a row in a server room. You can track power, label every unit, and export the rack as an image or PDF to document what's where. This template runs Rackula with server-side storage behind a password, so your layouts live on Railway instead of one browser.

The stack is two services, both upstream's official images pinned to a release:

- **Rackula** (`ghcr.io/rackulalives/rackula`) is the web app, served by nginx on a public domain. It checks every request with the API, so nothing is visible before you sign in.
- **API** (`ghcr.io/rackulalives/rackula-api`) stores layouts as YAML files on a volume, with automatic snapshots. It only listens on Railway's private network. Writes need a token that only the web service's nginx holds.

**Signed in from the start.** The template turns on Rackula's local auth with the username `admin` and a generated password. Sessions are signed with a generated secret, and CSRF protection is on.

**Tiny footprint.** Measured idle: Rackula ~45 MB and API ~95 MB. It runs on the Free plan.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| API | `ghcr.io/rackulalives/rackula-api:26.10.1` | Database |
| Rackula | `ghcr.io/rackulalives/rackula:26.10.1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | API | 3001 | API port. |
| `DATA_DIR` | API | /data | Layouts and device images on the volume. |
| `CORS_ORIGIN` | API | - | Browser origin allowed to call the API. Update it when you add a custom domain. |
| `RACKULA_API_PORT` | API | 3001 | API port (read by Rackula). |
| `RACKULA_AUTH_MODE` | API | local | Must match the Rackula service. |
| `RACKULA_TRUST_PROXY` | API | true | Trust X-Real-IP from Rackula's nginx for rate limiting. |
| `RACKULA_LOCAL_PASSWORD` | API | (secret) | Sign-in password (min 12 chars). Change it here and redeploy the API. |
| `RACKULA_LOCAL_USERNAME` | API | (secret) | Sign-in username. |
| `RACKULA_API_WRITE_TOKEN` | API | (secret) | Bearer token for write routes; the frontend's nginx adds it. |
| `RACKULA_AUTH_SESSION_SECRET` | API | (secret) | Signs session cookies. Changing it signs everyone out. |
| `PORT` | Rackula | 8080 | Port nginx listens on. |
| `API_HOST` | Rackula | - | API service on the private network. |
| `API_PORT` | Rackula | 3001 | API port. |
| `NGINX_RESOLVER` | Rackula | [fd12::10] ipv6=off | Railway's internal DNS for resolving the API. |
| `API_WRITE_TOKEN` | Rackula | (secret) | Injected by nginx on writes so only the frontend can change layouts. |
| `RACKULA_AUTH_MODE` | Rackula | local | local = username/password sign-in. Set to none on both services to make the app public. |
| `RACKULA_LISTEN_PORT` | Rackula | 8080 | Same as PORT; read by Rackula's nginx config. |
| `RACKULA_TRUST_PROXY` | Rackula | 1 | Railway's edge terminates HTTPS; use X-Forwarded-Proto for redirects. |
| `RACKULA_STORAGE_MODE` | Rackula | server | Layouts are saved on the API volume, not in the browser. |

## Configuration

- **Healthcheck:** `/health`
- **Volume:** `/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/rackula)
