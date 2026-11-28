# Deploy Plane Timetabling on Railway

Clash-free school timetables from your teachers, classes and rooms

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/plane-timetabling)

## About

Plane is a school timetabling app. You describe your school (its week, teachers, classes, rooms and subject
requirements), and Plane builds a clash-free timetable. You can then adjust the timetable by hand or with
the built-in Assistant, and print it per teacher, class or room.

The template deploys one service, the Plane web app. It has a persistent volume at `/data` for its SQLite
database, so your school's data survives restarts and redeploys. The app sends solving work to the shared
Plane engine. You don't need to run a solver yourself; you can enter a different engine URL later on the
Settings page.

On the first deploy, Railway generates two values:

- **`ADMIN_PASSWORD`** is the admin password. You'll find it in the service's Variables tab.
- **`SECRET_KEY`** signs the login cookie.

Open the service's domain and log in with that password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| plane-app | [twahidin/plane-timetabling-app](https://github.com/twahidin/plane-timetabling-app) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SECRET_KEY` | (secret) |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Python, JavaScript, CSS, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/plane-timetabling)
