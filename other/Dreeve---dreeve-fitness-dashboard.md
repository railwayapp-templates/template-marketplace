# Deploy Dreeve on Railway

Private dashboard for FIT, GPX and TCX rides and runs. Strava alternative.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dreeve-fitness-dashboard)

## About

![Dreeve self-hosted fitness dashboard showing yearly distance, activity charts and weekly training stats](https://raw.githubusercontent.com/dreeveapp/website/master/assets/dashboard.webp)

Deploy Dreeve on Railway and get a private dashboard for every ride, run, hike and swim you have ever recorded. Dreeve, formerly known as Statistics for Strava, has **2,200+ GitHub stars** and is open source under AGPL-3.0. Strava's subscription costs $11.99/month in the US; self-hosting Dreeve costs a few dollars a month, and the database and activity files stay on a volume you own.

---

Self-hosting a fitness dashboard usually means a VPS, Docker Compose, a reverse proxy, a TLS certificate, a cron job for backups and a plan for when the server reboots. Most athletes who want their own stats give up somewhere between the firewall rules and the certificate renewal.

Railway removes that work. The template provisions the service, attaches the volume, issues an HTTPS domain, generates the admin password and the session signing secret, and restarts the container if it ever stops. A health check on `/admin/login` confirms the app is ready before traffic reaches it.

**Strava sync is not set up out of the box.** This template starts Dreeve in file-import mode (`IMPORT_MODE=files`), so it needs no Strava API key and works on day one with FIT, GPX and TCX exports from Garmin, Wahoo, Coros, Polar, Apple Health or any bike computer. Connecting a live Strava account or a device connector is an extra step from the Dreeve documentation. The image is community packaging of the upstream v5.9.1 release, not an image published by the Dreeve project.

Typical cost: **about $5/month** on Railway's Hobby plan for one small service and a few GB of storage. Strava's individual plan is $79.99/year in the US and keeps your history on Strava's servers.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dreeve | `ghcr.io/onepush-dev/dreeve:v5.9.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `APP_URL` | - | Public HTTPS address of Dreeve; follows the Railway domain (must be the root of a domain) |
| `APP_SECRET` | (secret) | Generated secret that signs the admin session cookie; keep it stable (changing it logs the admin out) |
| `ADMIN_PASSWORD` | (secret) | Generated admin password; hashed with bcrypt at boot into ADMIN_PASSWORD_HASH. Sign in at /admin as admin |

## Configuration

- **Healthcheck:** `/admin/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/dreeve-fitness-dashboard)
