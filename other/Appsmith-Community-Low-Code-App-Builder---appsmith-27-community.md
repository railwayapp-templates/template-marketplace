# Deploy Appsmith Community Low-Code App Builder on Railway

Low-code internal tools builder, admin pre-created, sign-up closed

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/appsmith-27-community)

## About

Appsmith is an open-source low-code platform for building internal tools: admin panels, dashboards, CRUD apps and approval workflows on top of your databases and APIs. This community template runs Appsmith Community Edition 2.7.2 and creates the first administrator from Railway variables before the site goes online, with sign-up closed to strangers.

Appsmith ships as one all-in-one container: a Java backend, the editor, a realtime server, an embedded MongoDB for apps and users, an embedded Redis for sessions, and Caddy as the web server, all under supervisord. This template runs the official image with everything stored on one Railway volume. A fresh Appsmith normally shows a public page where the first visitor creates the administrator account. Here a small bootstrap creates it from variables, and Railway's healthcheck only passes once that is done, so the public domain is never routed to an unclaimed instance. Sign-up is disabled: invite your team from a workspace.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Appsmith | [baranberkay96/appsmith-railway](https://github.com/baranberkay96/appsmith-railway) (branch: main) (root: /services/appsmith) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8081 | Private healthcheck port (200 only after the administrator exists). The public domain targets Appsmith on 80. |
| `ADMIN_NAME` | Admin | Display name of the first administrator. |
| `ADMIN_EMAIL` | admin@example.com | Login e-mail of the first administrator, created on the first boot. |
| `ADMIN_PASSWORD` | (secret) | Password of the first administrator (8-48 characters). Used on the first boot, or with ADMIN_PASSWORD_RESET=true. |
| `APPSMITH_BASE_URL` | - | Public URL used in links and e-mails. Change it when you add a custom domain. |
| `APPSMITH_HTTP_PORT` | 80 | Port of Appsmith's web server inside the container (the public domain targets it). |
| `ADMIN_PASSWORD_RESET` | (secret) | true = set the password of ADMIN_EMAIL to ADMIN_PASSWORD on the next boot (recovery). Set back to false afterwards. |
| `APPSMITH_ADMIN_EMAILS` | - | Comma-separated e-mails with access to Admin Settings. |
| `APPSMITH_JAVA_HEAP_ARG` | -Xmx1024m | Java heap of the Appsmith backend. Raise (e.g. -Xmx2048m) for many users or large apps. |
| `APPSMITH_SIGNUP_DISABLED` | true | true = only invited users can join (invite them from a workspace). false opens sign-up to anyone who can reach the URL. |
| `APPSMITH_DISABLE_TELEMETRY` | true | Do not send anonymous usage data to Appsmith. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/appsmith-stacks`

**Category:** Other · **Tags:** appsmith, low-code, internal-tools, retool-alternative, admin-panel · **Languages:** Shell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/appsmith-27-community)
