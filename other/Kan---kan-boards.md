# Deploy Kan on Railway

Kanban boards, lists and cards for teams, with Trello import

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kan-boards)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/kan-boards?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=kan-boards)

[Kan](https://kan.bn/) is an open-source Trello alternative. It gives your team workspaces with boards, lists and cards, with labels, checklists, due dates, comments, attachments, an activity log, reusable board templates, public or private boards, and Trello import. This template runs Kan 0.6.0 on its own Postgres with a Railway bucket for files, creates your admin account on first boot and keeps sign-up invite-only.

The stack is two services and a bucket: Kan, Postgres and a Railway bucket.

- **Upstream's images, pinned.** Kan runs the official `ghcr.io/kanbn/kan` web image at a fixed release (0.6.0). The wrapper ([source](https://github.com/two-workspaces/kan)) adds upstream's migration bundle to the same container, so database migrations run on every start with no separate migrate service.
- **Admin on first boot, sign-up closed.** The admin account is created from `KAN_ADMIN_EMAIL` and the generated `KAN_ADMIN_PASSWORD`. Public sign-up is off, so only people you invite can create an account.
- **Attachments in a Railway bucket.** Card attachments go straight from the browser to the bucket through short-lived signed URLs, and the bucket is set up on boot to accept uploads from your Kan domain. Nothing is stored on the Kan container.
- **No email needed.** Sign-in is email and password, and you can add teammates with an invite link (below). Kan never needs to send an email to work.
- **Small footprint.** Kan idles at about 200 MB of RAM and Postgres at about 70 MB.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:17.11-alpine` | Database |
| Kan | [two-workspaces/kan](https://github.com/two-workspaces/kan) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | kan | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |
| `PORT` | Kan | 3000 | Port Railway routes to - leave as is |
| `S3_REGION` | Kan | - | Bucket region - leave as is |
| `S3_ENDPOINT` | Kan | - | Bucket for attachments and avatars - leave as is |
| `POSTGRES_URL` | Kan | - | Postgres connection - leave as is |
| `KAN_ADMIN_EMAIL` | Kan | - | Email you sign in with - the admin account is created on first boot |
| `S3_ACCESS_KEY_ID` | Kan | - | Bucket access key - leave as is |
| `BETTER_AUTH_SECRET` | Kan | (secret) | Signs sessions - auto-generated |
| `KAN_ADMIN_PASSWORD` | Kan | (secret) | Admin password, used on first boot only - change it later in Settings |
| `NEXT_PUBLIC_BASE_URL` | Kan | - | Public URL of Kan - set it to your custom domain after adding one |
| `S3_SECRET_ACCESS_KEY` | Kan | (secret) | Bucket secret key - leave as is |
| `NEXT_PUBLIC_DISABLE_SIGN_UP` | Kan | true | Only people you invite can create an account - set to false for open sign-up |
| `NEXT_PUBLIC_ALLOW_CREDENTIALS` | Kan | (secret) | Sign in with email and password |
| `NEXT_PUBLIC_AVATAR_BUCKET_NAME` | Kan | - | Bucket for avatars - leave as is |
| `NEXT_PUBLIC_ATTACHMENTS_BUCKET_NAME` | Kan | - | Bucket for card attachments - leave as is |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/auth/ok`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/kan-boards)
