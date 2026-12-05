# Deploy Postfalcon | Social Media Scheduler on Railway

Schedule and cross-post to Mastodon, Bluesky, Instagram, TikTok and more

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/social-media)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/social-media?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=postfalcon)

[Postfalcon](https://github.com/postfalcon/postfalcon) is an open-source social media scheduler. You write a post once, place it on a calendar, and Postfalcon publishes it on time to Mastodon, Bluesky, Telegram, Facebook, Instagram, Threads, YouTube, TikTok, Pinterest and LinkedIn (X too, on a paid X API plan). It has drag-to-reschedule, drafts, recurring posts, per-platform options, analytics pulled back from the platforms, a REST API, an MCP server for AI agents, and outbound webhooks. This template runs Postfalcon 1.0.0 on Railway with Postgres, media and backups on a volume, and the admin account ready on first boot.

This is a community template, not made or supported by the Postfalcon authors.

Deploy, wait for the green check, and open the Railway domain. Sign in with `ADMIN_EMAIL` (set it to your email before deploying) and the generated `ADMIN_PASSWORD`, both on the Postfalcon service's Variables tab. Change the password under Settings afterwards; the variable is only used to create the account on the first boot.

**Why the admin is created for you:** on a fresh Postfalcon server the first person to sign up becomes the admin. On a public address that could be a stranger, so this template creates the admin from your variables before the server starts, and sets sign-ups to invite-only. Open or close sign-ups, and create invite links, under Admin > Customers.

**Connecting accounts:** Mastodon, Bluesky and Telegram work straight away from the Accounts page. Every other platform needs your own developer app: add its keys as variables on the Postfalcon service (for example `FACEBOOK_APP_ID` and `FACEBOOK_APP_SECRET`, `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`, `TIKTOK_CLIENT_KEY` and `TIKTOK_CLIENT_SECRET`) and redeploy. Admin > Platforms > "How to set up" shows where to create each app and the callback URL to register, and [upstream's .env.example](https://github.com/postfalcon/postfalcon/blob/main/.env.example) lists every variable.

**Email:** without SMTP, verification and password-reset emails are written to the service's Deploy Logs instead of sent, so a forgotten admin password can still be reset by requesting a reset and opening the link from the logs. To send real email, fill in `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER` and `SMTP_PASS`.

**Your data:** posts, accounts and settings are in the Postgres service. Uploaded media and the nightly database backups (03:30 UTC, last 7 kept) are on the Postfalcon volume at `/data`. Redeploys and upgrades keep all of it. To keep media and backup copies in a bucket instead, set `S3_BUCKET`, `S3_ENDPOINT`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` and `S3_REGION`.

**Custom domain:** add it under the Postfalcon service's Settings > Networking, set `BASE_URL=https://social.example.com` (no trailing slash), redeploy, and update the callback URLs in your platform apps.

**One instance only:** the scheduler runs inside the server, so never scale the Postfalcon service to more than one replica, or every post is published twice.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postfalcon | [two-workspaces/postfalcon](https://github.com/two-workspaces/postfalcon) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:16` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Postfalcon | 3000 | Port Postfalcon listens on; the Railway domain points here. Leave it at 3000. |
| `BASE_URL` | Postfalcon | - | Address people and the social platforms reach Postfalcon at, without a trailing slash. Set it to your custom domain when you add one. |
| `SMTP_FROM` | Postfalcon | - | Optional: sender, for example Postfalcon <noreply@example.com>. Defaults to SMTP_USER. |
| `SMTP_HOST` | Postfalcon | - | Optional: SMTP server for verification and password-reset emails. Without all four SMTP values, emails are written to the deploy logs instead. |
| `SMTP_PASS` | Postfalcon | - | Optional: SMTP password. |
| `SMTP_PORT` | Postfalcon | 587 | Optional: SMTP port (587, or 465 for implicit TLS). |
| `SMTP_USER` | Postfalcon | (secret) | Optional: SMTP user name. |
| `ADMIN_EMAIL` | Postfalcon | admin@example.com | Email of the admin account, created on the first boot. Change it to yours before deploying. |
| `SIGNUP_MODE` | Postfalcon | invite | Who else may create an account: invite (one-time links from the admin), open or closed. Applied once; afterwards change it under Admin > Customers. |
| `DATABASE_URL` | Postfalcon | - | Postgres over the private network; leave as is. |
| `ADMIN_PASSWORD` | Postfalcon | (secret) | Generated password for the admin account; copy it from here to sign in. Only used on the first boot. |
| `SESSION_SECRET` | Postfalcon | (secret) | Signs sign-in sessions. Generated; keep it secret. |
| `POSTGRES_DB` | Postgres | postfalcon | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/social-media)
