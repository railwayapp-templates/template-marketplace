# Deploy openGym on Railway

Workout tracker, gym routines, strength progress and body weight logs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opengym-tracker)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opengym-tracker?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=opengym-tracker)

[openGym](https://github.com/DuarteSantos8/openGym) is a self-hosted workout tracker for planning gym routines, recording sets and following strength and body weight over time.

Open the openGym web domain, choose password sign-in and use `admin` with the generated `ADMIN_PASSWORD` from the **API** service. Change the password in Settings after signing in. The variable seeds the first account only.

Create invite codes in the admin dashboard for additional profiles. Open registration and guest mode are disabled. The owner exists before the API accepts traffic. For a custom domain set `RP_ID` on API to the hostname and `ORIGIN` to its HTTPS origin without a trailing slash. Keep a working password when switching domains because passkeys belong to the old hostname.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| API | [two-workspaces/opengym](https://github.com/two-workspaces/opengym) | Database |
| openGym | `ghcr.io/duartesantos8/opengym-web:1.4.7` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | API | 3000 | Private API port. Leave at 3000. |
| `RP_ID` | API | - | Public web hostname for passkeys. |
| `ORIGIN` | API | - | Exact HTTPS web origin without a trailing slash. |
| `ADMIN_PASSWORD` | API | (secret) | Generated first password for admin. Change it in the app after signing in. Only used on an empty volume. |
| `PORT` | openGym | 3000 | Upstream API port. Leave at 3000. |
| `BACKEND` | openGym | - | Private API hostname. |
| `RESOLVER` | openGym | [fd12::10] | Railway private DNS server for API discovery. Keep the brackets. |
| `NGINX_PORT` | openGym | 3000 | Web port. |

## Configuration

- **Healthcheck:** `/api/health`
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/opengym-tracker)
