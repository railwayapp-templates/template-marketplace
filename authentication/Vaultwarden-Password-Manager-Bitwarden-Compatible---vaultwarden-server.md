# Deploy Vaultwarden | Password Manager, Bitwarden Compatible on Railway

Bitwarden-compatible password vault you host. Sign-ups closed by default.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vaultwarden-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/vaultwarden-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=vaultwarden-server)

[Vaultwarden](https://github.com/dani-garcia/vaultwarden) is a lightweight server for the Bitwarden password manager. It works with the official Bitwarden apps, browser extensions and CLI, and serves its own web vault. This template runs Vaultwarden 1.37.5 on Railway with sign-ups closed, a hashed admin password, and a volume that keeps your vault across redeploys.

This is a community template, not made or supported by the Vaultwarden or Bitwarden projects.

Out of the box, Vaultwarden lets anyone who finds its address create an account. On a public Railway domain that means strangers can sign up on your server. This template sets `SIGNUPS_ALLOWED=false`, so only people you invite can register.

**First account:** put your email in `OWNER_EMAIL` when you deploy. On first boot the server invites that address, and you create your account at `https://‹your-domain›/#/signup` with that email. Without email sending set up, an invited address registers directly, with no link to click. If you left `OWNER_EMAIL` empty, open `https://‹your-domain›/admin`, sign in with `ADMIN_PASSWORD`, and invite yourself under **Users**.

**Admin panel:** `/admin` is protected by `ADMIN_PASSWORD`, which the template generates. It's turned into an Argon2id hash at boot, so the app never holds it in plain text. Find the password in the service's **Variables** tab.

**Your data:** the SQLite database, attachments and keys live on a volume at `/data`. After signing up, point any Bitwarden app at your domain: choose **Self-hosted** on the login screen and enter `https://‹your-domain›`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Vaultwarden | [two-workspaces/vaultwarden](https://github.com/two-workspaces/vaultwarden) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the web vault and API listen on. |
| `DOMAIN` | - | Public URL. Bitwarden clients and links in emails use it. Wired automatically. |
| `OWNER_EMAIL` | - | Your email. It's invited on first boot so you can create your account at /#/signup. Leave it empty to invite people from /admin instead. |
| `ADMIN_PASSWORD` | (secret) | Password for the admin panel at /admin (invite users, settings). Stored hashed inside the app. |
| `SIGNUPS_ALLOWED` | false | Keep false: with it on, anyone who finds your URL can create an account on your server. |

## Configuration

- **Healthcheck:** `/alive`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Authentication · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/vaultwarden-server)
