# Deploy Vikunja | (Just Updated) Self-Hosted To-Do and Project Manager, REST API, Sign-Up Closed, Admin Preset on Railway

Vikunja to-do and project API, sign-up closed, admin preset, data kept

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vikunja-or-just-updated-self-hosted-to-d)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the session-signing secret and the administrator's credential are generated, the administrator account `admin` is created at first boot, public registration is closed, and the database and uploaded files sit on a volume. Vikunja is the open-source, self-hosted to-do and project manager with lists, Kanban, Gantt and table views, and a REST API.

This template runs one service, **vikunja**: the upstream Vikunja 2.8.0 image (pinned by digest) through a thin wrapper, with a volume at `/db` holding the SQLite database and every uploaded attachment. The volume survives redeploys, so projects, tasks, users and files persist. The service listens on Railway's injected `PORT`, and the healthcheck is `GET /api/v1/info`.

**What the wrapper fixes.** Upstream ships with open registration and creates no account, so a fresh public deploy either lets any visitor register or needs a person to register first. The wrapper turns registration off and creates the administrator from the generated credential before the server listens, so the first request already meets a closed instance with a known login. The upstream image is a static binary on an empty filesystem with no shell, so the wrapper also copies it onto a minimal Alpine base to run a boot script, fix volume ownership and drop privileges.

**Using it.** Sign in at the public URL as `admin` with the value of `VIKUNJA_ADMIN_PASSWORD`, then create further users from the administrator's side or through the API. The administrator's address is the placeholder `admin@example.com`; to use your own, add a `VIKUNJA_ADMIN_EMAIL` variable before the first deploy (and `VIKUNJA_ADMIN_USERNAME` to rename the account). Outgoing email is not configured; add the upstream `VIKUNJA_MAILER_*` variables described in the Vikunja documentation to enable reminders and password resets.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `vikunja` service)
- Private URL: `http://vikunja.railway.internal:8080`
- Credentials: the variable `VIKUNJA_ADMIN_PASSWORD` on the `vikunja` service, for the user `admin`; the variable `VIKUNJA_SERVICE_SECRET` signs sessions and is not a login
- Auth: `POST /api/v1/login` with `{"username":"admin","password":"..."}` returns a JSON token; send it as `Authorization: Bearer TOKEN` on every other call. A request with no token or a wrong token answers 401, and a wrong login answers 403. Public sign-up is closed.
- Health: `GET /api/v1/info` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| vikunja | `ghcr.io/bon5co/vikunja-railway:2.8.0@sha256:11de9bb02da75470e5d5f94cf5cb2853249dfb0986ad805c1ba2fac33ce7a6bd` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `VIKUNJA_ADMIN_PASSWORD` | (secret) |
| `VIKUNJA_SERVICE_SECRET` | (secret) |

## Configuration

- **Healthcheck:** `/api/v1/info`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/db`

**Category:** Other

[View on Railway →](https://railway.com/deploy/vikunja-or-just-updated-self-hosted-to-d)
