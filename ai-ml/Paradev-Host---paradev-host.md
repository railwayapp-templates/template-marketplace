# Deploy Paradev Host on Railway

Paradev Host [Nov '26] (Claude Code/Codex/Parallel AI Agents) Self Host

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paradev-host)

## About

Paradev has two halves: the app you use (desktop, CLI, mobile) and the **host** that actually holds the repos, terminals and running agents. The host is a headless daemon started with `superset start`. Normally it runs on the same computer as the app. Remote hosts let it run somewhere else and connect back through the **Paradev Relay**.

This template deploys that host as a long-running Railway service:

- **Host daemon:** `superset start`, registered with the Paradev Relay under your account and organization.
- **Persistent volume:** keeps cloned repos, worktrees, the host database and agent credentials across redeploys.
- **Toolchain:** `git`, `gh` and the common agent CLIs (Claude Code, Codex and others) on `PATH`.
- **No public domain needed:** the host connects out to the relay, so there is no inbound port to expose or secure.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Paradev Host | [kadumedim/paradev-railway-host](https://github.com/kadumedim/paradev-railway-host) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `GH_TOKEN` | (secret) | Optional, you can login through the terminal. |
| `OPENAI_API_KEY` | (secret) | Optional, you can login through the terminal. |
| `SUPERSET_API_KEY` | (secret) | You can generate in the app settings. |
| `ANTHROPIC_API_KEY` | (secret) | Optional, you can login through terminal. |

## Configuration

- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/paradev-host)
