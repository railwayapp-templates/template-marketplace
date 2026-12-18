# Deploy gnomon on Railway

Self-hosted gnomon dashboard for your team's AI-assisted coding profiles.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gnomon)

## About

gnomon reads the AI coding-agent transcripts already on each developer's machine (Claude Code, Codex, Gemini CLI, Cursor and others) and turns a month of them into a profile of how they build and how well they work with agents. This template hosts the team dashboard, where those profiles come together.

The dashboard is one Next.js service with a volume mounted at `/data`, which holds its SQLite database, its signing secret and the AI coach cache. The template generates two secrets: `TEAM_TOKEN`, which teammates use to upload from the CLI, and `DASHBOARD_KEY`, which opens the team view. Copy both from the service's Variables tab after the deploy. Each teammate then runs `uvx gnomon-cli --dashboard-url=`. Only a summary is uploaded; prompts and file contents never leave anyone's machine. Add an Anthropic key in `LLM_API_KEY` to turn on the AI coach. Railway's free plan is enough for a team.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gnomon | [xmartlabs/gnomon](https://github.com/xmartlabs/gnomon) (root: dashboard) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port the dashboard listens on inside the container. Leave it at 3000. |
| `TEAM_TOKEN` | (secret) | Shared token your team uses to upload from the CLI. It does not open the dashboard. Generated for you; copy it from this service's Variables tab. |
| `LLM_API_KEY` | (secret) | Optional. An Anthropic API key that turns on the AI coach. Leave it empty to run without the coach. |
| `DASHBOARD_KEY` | - | Key that opens the dashboard, which shows everyone's metrics. Keep it for whoever reads the whole team. Generated for you; rotating it signs every browser out. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics · **Languages:** Python, TypeScript, Shell, CSS, JavaScript, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/gnomon)
