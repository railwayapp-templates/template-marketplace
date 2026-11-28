# Deploy openGym v1 Self-Hosted Workout Tracker on Railway

Plan routines, log workouts and track body weight on your own server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opengym-v1-self-hosted-workout-tracker)

## About

openGym is an open-source (AGPL-3.0) gym and body-weight tracker: plan routines, run guided workouts with supersets, warm-ups and cardio, see which muscles you trained and track your weight and PRs. This community template runs openGym 1.4.3 from the official images with an owner account and closed sign-up from the first request.

openGym has two parts: a Node API that keeps every account, passkey and workout as JSON files in one data directory, and an nginx front end that serves the installable web app and the exercise animations and proxies `/api` to the API on the same origin, which passkeys require. Hosting it well means HTTPS on a fixed host name, a persistent volume for the data directory, a proxy that can find the API, and a first account nobody else can claim. On a fresh openGym anyone who opens the URL can sign up. This template creates your owner (admin) profile from Railway variables before the API accepts requests, turns sign-up into invite-only and hides guest mode, so the instance is private from the start.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openGym | [baranberkay96/opengym-railway](https://github.com/baranberkay96/opengym-railway) (branch: main) (root: /services/web) | Web service |
| openGym API | [baranberkay96/opengym-railway](https://github.com/baranberkay96/opengym-railway) (branch: main) (root: /services/api) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | openGym | 8080 | Port nginx listens on (Railway's domain and healthcheck) and, in openGym's web image, also the API port it proxies /api to. Keep 8080 on both services. |
| `BACKEND` | openGym | - | Private host name of the openGym API service; /api is proxied to it. |
| `RESOLVER` | openGym | auto | DNS server nginx uses to look up BACKEND. auto reads Railway's from /etc/resolv.conf. |
| `NGINX_PORT` | openGym | 8080 | Port nginx listens on. Keep it equal to PORT. |
| `OPENGYM_VERSION` | openGym | 1.4.3 | openGym release for both services (web and API images, used as a build argument). Change it, then redeploy both. |
| `MEDIA_UPLOAD_MAX` | openGym | 48m | Largest photo or video upload nginx passes to the API (nginx size). Keep it above the API's MEDIA_VIDEO_MAX_MB (40). |
| `NGINX_WORKER_PROCESSES` | openGym | 2 | nginx worker processes (1-64 or auto). auto would start one per host CPU, dozens on Railway. |
| `OPENGYM_REAL_IP_HEADER` | openGym | X-Real-IP | Header Railway's edge puts the visitor address in, so per-address sign-in limits count real visitors. off = every visitor counts as Railway's edge. |
| `PORT` | openGym API | 8080 | Port the API listens on (private network and healthcheck). The openGym web service proxies to it; keep 8080 on both services. |
| `RP_ID` | openGym API | - | Host name passkeys are bound to: the domain people open openGym on. Set it and ORIGIN to your custom domain if you add one. |
| `ORIGIN` | openGym API | - | Full https address openGym is served from. Checked on every sign-in and sync; keep it in step with RP_ID. |
| `RP_NAME` | openGym API | openGym | Name shown in the passkey prompt. |
| `AUDIT_IP` | openGym API | off | Visitor addresses in the admin activity log: off, net (network only) or full. |
| `DATA_DIR` | openGym API | /data | Where openGym keeps everything (db.json, per-profile state, uploads, session key, push keys). Must stay on the /data volume. |
| `ALLOW_GUEST` | openGym API | 0 | 0 hides 'Continue without account' (browser-only guest mode). 1 shows it. |
| `INVITE_ONLY` | openGym API | 1 | 1 = new profiles need an invite code from the admin dashboard (sign-up closed). 0 opens sign-up to anyone with the URL. |
| `TRUST_PROXY` | openGym API | 1 | Read the visitor address from the headers the openGym web service overwrites, for per-address sign-in limits. Keep 1. |
| `DEFAULT_LANG` | openGym API | - | Optional default language for the sign-in screen and new profiles (en, de, es, fr, pt-BR, ...). |
| `SESSION_DAYS` | openGym API | 90 | How long a sign-in lasts, in days (openGym's default). Applies to new sign-ins only. |
| `VAPID_SUBJECT` | openGym API | - | Optional contact for push services, e.g. mailto:you@example.com. Empty = ORIGIN. |
| `COACH_DISABLED` | openGym API | 0 | 1 keeps the optional AI Coach off for good. With 0 it stays off until an admin connects a provider. |
| `MEDIA_QUOTA_MB` | openGym API | 200 | Upload space per profile for exercise and workout photos and videos, in MB (0 = no cap). |
| `PASSWORD_LOGIN` | openGym API | (secret) | 1 = name or e-mail plus password sign-in next to passkeys. The owner needs it until they add a passkey. |
| `OPENGYM_VERSION` | openGym API | - | Follows OPENGYM_VERSION on the openGym service, so the API and web images are always the same release. |
| `MEDIA_MIN_FREE_MB` | openGym API | 200 | Uploads are refused when the volume has less free space than this, so workout saves never hit a full disk. |
| `OPENGYM_OWNER_NAME` | openGym API | Owner | Profile name of the owner (admin) created on the first boot; you sign in with it. openGym cannot rename profiles, so pick your own name before deploying. |
| `OPENGYM_OWNER_EMAIL` | openGym API | - | Optional e-mail the owner can sign in with instead of the name. openGym never sends mail to it. |
| `OPENGYM_OWNER_PASSWORD` | openGym API | (secret) | Owner password, generated at deploy. Read on the first boot only; change it later in Settings, Account. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Tags:** opengym, fitness, workout-tracker, gym, body-weight · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/opengym-v1-self-hosted-workout-tracker)
