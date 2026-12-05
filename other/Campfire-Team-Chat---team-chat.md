# Deploy Campfire Team Chat on Railway

Basecamp's group chat: rooms, DMs, files, search, bots. Slack alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/team-chat)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/team-chat?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=campfire)

[Campfire](https://github.com/basecamp/once-campfire) is the group chat Basecamp (37signals) built and then open-sourced under the MIT licence: rooms with access controls, direct messages, file attachments with previews, search, @mentions, Web Push notifications and a bot API. It is a simple self-hosted alternative to Slack for a team or a community. This template runs Campfire 1.6.0 on Railway as one service with a volume, with the administrator ready on the first boot.

This is a community template, not made or supported by Basecamp or 37signals.

Before deploying, set `ADMIN_EMAIL` to your email. Deploy, wait for the green check, open the Railway domain and sign in with that email and the password in the Campfire service's `ADMIN_PASSWORD` variable (generated for you). Change the password under your profile afterwards.

**Inviting your team:** open the account settings (the gear) and copy the join link. Anyone with that link can create an account; you can reset it to a new one there at any time. Without the link nobody can sign up.

**Why the administrator is created for you:** a fresh Campfire shows a first-run wizard to whoever opens it first, and that person becomes the administrator. On a public Railway address that could be a stranger, so this template creates your administrator on the first boot before the public port opens, and the wizard is closed from the start.

**The sign-in page shows the administrator's email** as the contact for people who forget their password. Use an address you're happy to show, or change it later in your profile.

**Your data:** the SQLite database, uploaded files and the Web Push keys are all on the service's volume at `/rails/storage`. Redeploys and upgrades keep them, and pending migrations run on boot.

**Custom domain:** add it under the Campfire service's Settings > Networking, then set `BASE_URL=https://chat.example.com`.

**Email (optional):** with `SMTP_ADDRESS`, `SMTP_USERNAME`, `SMTP_PASSWORD` and `MAILER_FROM_ADDRESS` set, people can reset their own passwords. Railway allows outbound SMTP on the Pro plan only. Without email, an administrator copies a sign-in link from the person's profile and sends it to them.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Campfire | [two-workspaces/campfire](https://github.com/two-workspaces/campfire) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Campfire listens on; the Railway domain points here. Leave it at 8080. |
| `YJIT` | false | true turns on Ruby's YJIT compiler: faster pages for more memory in every Ruby process. Leave it off on 0.5 GB. |
| `BASE_URL` | - | Campfire's public address, used for links in emails. Set it to your custom domain when you add one. |
| `SMTP_PORT` | 587 | SMTP port; 587 uses STARTTLS. For port 465 also set SMTP_TLS=true. |
| `ADMIN_NAME` | Admin | Display name of the administrator, used on the first boot. |
| `ADMIN_EMAIL` | admin@example.com | Email of the administrator, created on the first boot. Change it before deploying: you sign in with it, and Campfire shows it on the sign-in page as the contact for help. |
| `SMTP_ADDRESS` | - | Optional: SMTP server (for example smtp.postmarkapp.com). With it and MAILER_FROM_ADDRESS set, people can reset their own passwords. Railway allows outbound SMTP on the Pro plan only. |
| `SMTP_PASSWORD` | (secret) | Optional: SMTP password. |
| `SMTP_USERNAME` | (secret) | Optional: SMTP user name. |
| `ADMIN_PASSWORD` | (secret) | Password of the administrator, set on the first boot (at least 12 characters). Generated; read it here to sign in, then change it in your profile. |
| `JOB_CONCURRENCY` | 0 | 0 runs background jobs (notifications, bot webhooks, unread badges) inside the web process, which fits 0.5 GB. 1 or more starts separate Resque workers instead (about 300 MB for the manager and the first worker); use that from 1 GB up. |
| `SECRET_KEY_BASE` | (secret) | Signs sessions and cookies. Generated; keep it the same or everyone is signed out. |
| `WEB_CONCURRENCY` | 0 | Web server processes. 0 runs one process with threads, which fits 0.5 GB. Each extra process is another copy of the app (about 160 MB idle, more under load), so raise it only on a bigger plan for a busy team. |
| `VIPS_CONCURRENCY` | 1 | Threads libvips uses to make image previews. 1 keeps memory low. |
| `MAILER_FROM_ADDRESS` | - | Optional: who emails come from, for example Campfire <chat@example.com>. Email stays off until this is set. |
| `CAMPFIRE_RESPONSE_CACHE_MB` | 16 | Memory for cached room, message and search pages in each web process, in MB. 16 suits 0.5 GB; upstream's default is 64. |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/rails/storage`

**Category:** Other · **Languages:** Ruby, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/team-chat)
