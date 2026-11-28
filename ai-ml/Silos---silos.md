# Deploy Silos on Railway

The open framework for running Claude Code and OpenCode agents your way

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/silos)

## About

Silos is an open-source web console that runs Claude Code and OpenCode agents as a team. Every agent is
  someone: a name, a mission, a working folder, its skills, secrets and limits — and its real terminal console,
  in your browser. One inbox, *Needs you*, holds every question, approval and failed run.

  ![A conversation with a Claude Code agent in
  Silos](https://raw.githubusercontent.com/cheapestinference/silos/main/docs/images/conversation-dark.webp)

  ## About Hosting Silos

  This template runs Silos as one service from the released image, `ghcr.io/cheapestinference/silos:latest`,
  with one volume at `/data` and no database: the filesystem is the source of truth. The image carries the
  server, the web UI, tmux and the Claude Code CLI. Sign-in is ready for you: fill in `SILOS_OWNER_EMAIL` and
  log in with Google or an email link through Silos ID — there is no auth provider to set up. An access token
  (`SILOS_TOKEN`) is generated for every deploy as a second way in. Once inside, sign in to Claude with your
  own subscription from the instance's console; your transcripts and state stay on your volume. Railway's image
  auto-updates move the instance to each new release.

  ## Common Use Cases

  - Keep a fleet of coding agents always on in the cloud: each with its repository, mission and permissions,
  working on a heartbeat, a schedule or a webhook.
  - Hand out work in a sentence and answer agents' questions from your phone, with push notifications and a
  daily digest.
  - Run a small company's standing roles — support inbox, operations, finance chores — as agents you can see
  and audit.

  ## Dependencies for Silos Hosting

  - A Claude subscription (or an API key / another provider through OpenCode) to run the agents. You sign in
  inside your instance; Silos never stores it elsewhere.
  - A Google account or an email address for sign-in through Silos ID.

  ### Deployment Dependencies

  - Source and documentation: https://github.com/cheapestinference/silos
  - This template's settings, variables and volume:
  https://github.com/cheapestinference/silos/blob/main/docs/deploy/railway-template.md
  - Website: https://silosplatform.com

  ### Implementation Details

  | Variable | What it is |
  |---|---|
  | `SILOS_OWNER_EMAIL` | The only email allowed to sign in. You fill it in when you deploy. |
  | `SILOS_TOKEN` | The owner's access token, generated per deploy (`${{secret(32)}}`). Open
  `https:///?token=` if you ever need a way in without Silos ID. |

  Everything persistent lives on the `/data` volume (`~/.claude` and `~/.silos`). Keep one replica and leave
  serverless sleep off: the resident scheduler runs automations with nobody watching. Agents have passwordless
  sudo inside the container; the isolation is the container itself, so run one instance per owner.

  ## Why Deploy Silos on Railway?

  Railway is a singular platform to deploy your infrastructure stack. Railway will host your infrastructure so
  you don't have to deal with configuration, while allowing you to vertically and horizontally scale it.

  By deploying Silos on Railway, you are one step closer to supporting a complete full-stack application with
  minimal burden. Host your servers, databases, AI agents, and more on Railway.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Silos | `ghcr.io/cheapestinference/silos:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3210 | - |
| `SILOS_TOKEN` | (secret) |   Your access token, generated for you. A second way in: https://<your-domain>/?token=<this value> |
| `SILOS_OWNER_EMAIL` | - |   The only email allowed to sign in to your Silos (Google or an email link). Use your own. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/silos)
