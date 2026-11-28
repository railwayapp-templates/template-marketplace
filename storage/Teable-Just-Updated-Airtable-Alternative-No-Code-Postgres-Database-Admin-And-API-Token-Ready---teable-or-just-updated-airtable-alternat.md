# Deploy Teable | (Just Updated) Airtable Alternative, No-Code Postgres Database, Admin And API Token Ready on Railway

Teable Airtable alternative on Postgres, admin login generated

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/teable-or-just-updated-airtable-alternat)

## About

**Built for an LLM agent to deploy and use.** There is no manual deploy step and nothing to fill in: the admin login and every secret are generated at deploy time, public signup is closed, the contract below lists every URL and variable name, and one working script signs in, mints an API token and creates a space, base, table and record. An agent reads its variables, runs the curl, and has a spreadsheet-style database it can write to.

Teable is an open-source no-code database and Airtable alternative: grids, forms, kanban and calendar views on top of a real PostgreSQL database, with a REST API. This template runs the official image with PostgreSQL, an admin user already created and signup locked.

This template runs two services: the official `ghcr.io/teableio/teable` image (pinned by digest, with its bundled Redis cache) and **PostgreSQL** (volume at `/var/lib/postgresql`). The Teable service has a volume at `/app/.assets` for uploaded files. At every boot the image migrates the database; on the first boot the service signs up the admin user from the generated variables (Teable makes the first user the instance admin) and turns public signup off, then never touches those settings again, so anything you change in the admin panel stays changed. Teable binds Railway's `$PORT`.

### Agent contract

- Public URL: `PUBLIC_ORIGIN` (`https://`), on the `teable` service
- Private URL: `http://teable.railway.internal:8080`
- Credentials: `TEABLE_ADMIN_EMAIL` and `TEABLE_ADMIN_PASSWORD` on the `teable` service (browser sign-in at `/auth/login`). The bundled database password is `POSTGRES_PASSWORD` on the `postgres` service.
- Auth: sign in with `POST /api/auth/signin` for a session cookie, then create a personal access token with `POST /api/access-token` and send it as `Authorization: Bearer `
- Health: `GET /health` returns 200 with no auth

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:15@sha256:baa22e6286bf832cb147b8bb5aa9d8bc999846d69c21d11bf63f58fbeed1fa48` | Database |
| teable | `ghcr.io/teableio/teable:release.2026-10-27T02-17-21Z.3593@sha256:cf866b6ab8c752b7839f16b686e01684a67b4a61b69f5bad4007147944bdc0a3` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `SECRET_KEY` | teable | (secret) |
| `BACKEND_JWT_SECRET` | teable | (secret) |
| `TEABLE_ADMIN_PASSWORD` | teable | (secret) |
| `BACKEND_SESSION_SECRET` | teable | (secret) |
| `BACKEND_ACCESS_TOKEN_ENCRYPTION_IV` | teable | (secret) |
| `BACKEND_ACCESS_TOKEN_ENCRYPTION_KEY` | teable | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'echo IyEvYmluL2Jhc2gKIyBSYWlsd2F5IGJvb3QgZm9yIHRoZSBUZWFibGUgYXBwIHNlcnZpY2UuCiMKIyBSdW5zIHRoZSBpbWFnZSdzIG93biBzY3JpcHRzL3N0YXJ0LnNoIChtaWdyYXRlLCBpbnRlcm5hbCBSZWRpcywgYXBwKSBpbiB0aGUKIyBiYWNrZ3JvdW5kLCB0aGVuIGNyZWF0ZXMgdGhlIGZpcnN0IHVzZXIsIHdoaWNoIFRlYWJsZSBtYWtlcyB0aGUgaW5zdGFuY2UKIyBhZG1pbiwgZnJvbSBURUFCTEVfQURNSU5fRU1BSUwgLyBURUFCTEVfQURNSU5fUEFTU1dPUkQsIGFuZCBjbG9zZXMgcHVibGljCiMgc2lnbnVwIHNvIGEgc3RyYW5nZXIgY2Fubm90IHJlZ2lzdGVyIG9uIGEgZnJlc2ggZGVwbG95bWVudC4gQSBtYXJrZXIgb24gdGhlCiMgdm9sdW1lIG1ha2VzIHRoaXMgcnVuIG9uY2U6IGFuIGFkbWluIHdobyByZW9wZW5zIHNpZ251cCBsYXRlciBrZWVwcyBpdCBvcGVuLgpzZXQgLXUKY2QgL2FwcAoKZXhwb3J0IEJBQ0tFTkRfQ0FDSEVfUFJPVklERVI9cmVkaXMKIyBSYWlsd2F5IGluamVjdHMgUE9SVCAoODA4MCk7IHRoZSBlZGdlIGFuZCB0aGUgaGVhbHRoY2hlY2sgYm90aCBkaWFsIGl0LgpQT1JUPSIke1BPUlQ6LTMwMDB9IgpleHBvcnQgUE9SVApCQVNFPSJodHRwOi8vMTI3LjAuMC4xOiR7UE9SVH0iCk1BUks9L2FwcC8uYXNzZXRzLy5yYWlsd2F5LWJvb3RzdHJhcHBlZAoKYmFzaCBzY3JpcHRzL3N0YXJ0LnNoICYKQVBQX1BJRD0kIQoKYm9vdHN0cmFwKCkgewogIGxvY2FsIGkgY29kZSBqYXIgY3JlZHMKICBbIC1lICIkTUFSSyIgXSAmJiB7IGVjaG8gIltib290c3RyYXBdIGFscmVhZHkgZG9uZSI7IHJldHVybiAwOyB9CiAgY29kZT0wMDAKICBmb3IgaSBpbiAkKHNlcSAxIDEyMCk7IGRvCiAgICBjb2RlPSQoY3VybCAtcyAtbyAvZGV2L251bGwgLXcgJyV7aHR0cF9jb2RlfScgIiRCQVNFL2hlYWx0aCIgfHwgdHJ1ZSkKICAgIFsgIiRjb2RlIiA9ICIyMDAiIF0gJiYgYnJlYWsKICAgIHNsZWVwIDUKICBkb25lCiAgWyAiJGNvZGUiID0gIjIwMCIgXSB8fCB7IGVjaG8gIltib290c3RyYXBdIGFwcCBuZXZlciBiZWNhbWUgaGVhbHRoeSI7IHJldHVybiAwOyB9CgogIGphcj0kKG1rdGVtcCkKICBjcmVkcz0ie1wiZW1haWxcIjpcIiR7VEVBQkxFX0FETUlOX0VNQUlMfVwiLFwicGFzc3dvcmRcIjpcIiR7VEVBQkxFX0FETUlOX1BBU1NXT1JEfVwifSIKICBjb2RlPSQoY3VybCAtcyAtbyAvdG1wL3NpZ251cC5vdXQgLXcgJyV7aHR0cF9jb2RlfScgLWMgIiRqYXIiIC1IICdDb250ZW50LVR5cGU6IGFwcGxpY2F0aW9uL2pzb24nIC1kICIkY3JlZHMiICIkQkFTRS9hcGkvYXV0aC9zaWdudXAiIHx8IHRydWUpCiAgaWYgWyAiJGNvZGUiICE9ICIyMDEiIF0gJiYgWyAiJGNvZGUiICE9ICIyMDAiIF07IHRoZW4KICAgICMgUmVnaXN0ZXJlZCBieSBhbiBlYXJsaWVyIGRlcGxveW1lbnQgdGhhdCB3YXMgcmVwbGFjZWQgYmVmb3JlIGl0IGZpbmlzaGVkLgogICAgY29kZT0kKGN1cmwgLXMgLW8gL3RtcC9zaWduaW4ub3V0IC13ICcle2h0dHBfY29kZX0nIC1jICIkamFyIiAtSCAnQ29udGVudC1UeXBlOiBhcHBsaWNhdGlvbi9qc29uJyAtZCAiJGNyZWRzIiAiJEJBU0UvYXBpL2F1dGgvc2lnbmluIiB8fCB0cnVlKQogIGZpCiAgaWYgWyAiJGNvZGUiICE9ICIyMDEiIF0gJiYgWyAiJGNvZGUiICE9ICIyMDAiIF07IHRoZW4KICAgIGVjaG8gIltib290c3RyYXBdIGNvdWxkIG5vdCBzaWduIHVwIG9yIHNpZ24gaW4gYXMgJHtURUFCTEVfQURNSU5fRU1BSUx9IChIVFRQICRjb2RlKTsgbGVhdmluZyBzaWdudXAgYXMgaXQgaXMiCiAgICBybSAtZiAiJGphciI7IHJldHVybiAwCiAgZmkKICBlY2hvICJbYm9vdHN0cmFwXSBhZG1pbiAke1RFQUJMRV9BRE1JTl9FTUFJTH0gcmVhZHkiCiAgY29kZT0kKGN1cmwgLXMgLW8gL3RtcC9zZXR0aW5nLm91dCAtdyAnJXtodHRwX2NvZGV9JyAtYiAiJGphciIgLVggUEFUQ0ggLUggJ0NvbnRlbnQtVHlwZTogYXBwbGljYXRpb24vanNvbicgXAogICAgLWQgJ3siZGlzYWxsb3dTaWduVXAiOnRydWV9JyAiJEJBU0UvYXBpL2FkbWluL3NldHRpbmciIHx8IHRydWUpCiAgZWNobyAiW2Jvb3RzdHJhcF0gcHVibGljIHNpZ251cCBjbG9zZWQ6IEhUVFAgJGNvZGUiCiAgWyAiJGNvZGUiID0gIjIwMCIgXSAmJiB0b3VjaCAiJE1BUksiCiAgcm0gLWYgIiRqYXIiCn0KCmJvb3RzdHJhcCAmCndhaXQgIiRBUFBfUElEIgo= | base64 -d > /tmp/boot.sh; exec /bin/bash /tmp/boot.sh'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/.assets`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/teable-or-just-updated-airtable-alternat)
