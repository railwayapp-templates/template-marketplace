# Deploy Crumbs on Railway

Self-hosted Google Keep alternative: notes, checklists, images and tags

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/crumbs)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/crumbs?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=crumbs)

[Crumbs](https://github.com/bretzel-app/crumbs) is a self-hosted, privacy-first notes app in the spirit of Google Keep: a grid of colour-coded notes and checklists with images, tags, pins, archive and trash, full-text search and version history. It installs as an app on phones and desktops and keeps working offline, syncing when you're back. You can share notes with other users on your instance or by public link, and AI assistants can read and write your notes through its built-in MCP server. This template runs Crumbs 0.38.0 on Railway with a persistent volume and an admin account that is ready before the site goes public.

Deploy, wait for the green check, and open the Railway domain. Sign in with `ADMIN_EMAIL` and the generated `ADMIN_PASSWORD`, both on the service's Variables tab. Set `ADMIN_EMAIL` to your own address before deploying if you like; you can change both later in **Settings > Profile**.

**Nobody else can claim your instance.** Crumbs normally makes the first visitor of its setup page the admin. This template creates the admin from your variables on the first boot, before Crumbs listens on the public domain, so the setup page is closed from the first request. Crumbs has no self sign-up: add family or team members yourself in **Settings > Users**.

**Your notes live on the volume at `/data`:** the SQLite database and every uploaded image. Redeploys, restarts and Crumbs upgrades keep them.

**Install it as an app:** open the domain on your phone and use "Add to Home Screen" (iOS) or "Install app" (Android, Chrome, Edge). It works offline and syncs when it reconnects.

**Forgot the admin password?** Crumbs has no reset email. Set a new `ADMIN_PASSWORD` and add `RESET_ADMIN_PASSWORD=true` on the Variables tab. After the restart the admin signs in with the new password; then remove `RESET_ADMIN_PASSWORD`. Changing `ADMIN_PASSWORD` alone does nothing after the first boot.

**Custom domain:** add it in Settings > Networking, then set `ORIGIN=https://notes.example.com` (exactly what you type in the browser, no trailing slash). Without the right `ORIGIN`, image uploads are refused.

**Connect an AI assistant (MCP):** in Crumbs, create an API key in **Settings**, then point your MCP client at `https://your-app.up.railway.app/api/mcp` with the header `Authorization: Bearer ‹key›`.

**Optional extras**, set as variables:
- **Sign in with Google, GitHub or any OIDC provider** (Authentik, Keycloak, Okta…): `AUTH_GOOGLE_CLIENT_ID`/`AUTH_GOOGLE_CLIENT_SECRET`, `AUTH_GITHUB_CLIENT_ID`/`AUTH_GITHUB_CLIENT_SECRET`, or `AUTH_OIDC_ISSUER`/`AUTH_OIDC_CLIENT_ID`/`AUTH_OIDC_CLIENT_SECRET`. The callback is `https://‹your-domain›/api/auth/oauth/‹google|github|oidc›/callback`. Accounts are invite-only: create the user in Settings > Users with the same email first.
- **Email notifications** (shares, welcome mails, lockout alerts): `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| crumbs | [two-workspaces/crumbs](https://github.com/two-workspaces/crumbs) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port Crumbs listens on. Do not change. |
| `ADMIN_EMAIL` | admin@example.com | Email of the admin account, created on the first boot. Use your own; you sign in with it. |
| `ADMIN_PASSWORD` | (secret) | Admin password, generated for you and used on the first boot only. Change it later in Settings > Profile. |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/crumbs)
