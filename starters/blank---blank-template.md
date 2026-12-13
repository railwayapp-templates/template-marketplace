# Deploy blank on Railway

A blank page Claude builds into an app, one change you approve at a time

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/blank-template)

## About

blank is a page with nothing on it yet, made on [catboat](https://github.com/blueshed/catboat) (Bun and SQLite). Give Claude its way in, and ask it what it can make: a shopping list, a task board, whatever you need. Each change Claude writes waits on the page for you to try on a copy, and to approve.

The template runs one Bun service from [blueshed/blank](https://github.com/blueshed/blank), with a volume at `/data` that holds its store (one SQLite file) and the files people keep. Each deploy makes its own sign-in token, agent token and link key. Production prints no link, so to sign in: open the service's **Variables**, copy `ROOT_TOKEN`, and go to `https://YOUR-DOMAIN/in/ROOT_TOKEN`, putting in your domain and that token. The page then shows the command that gives Claude its door. On the Free plan the service sleeps when idle and wakes on the next visit.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| blank | [blueshed/blank](https://github.com/blueshed/blank) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `BLANK` | /data/blank.sqlite | The store, one SQLite file, on the volume |
| `FILES` | /data/files | The folder for the files people keep, on the volume |
| `LINK_KEY` | - | Seals the links kept in the store; made for each deploy |
| `NODE_ENV` | production | production: no default tokens, and no link printed at the start |
| `ROOT_TOKEN` | (secret) | The first member's sign-in: go to /in/<ROOT_TOKEN> |
| `WRITER_TOKEN` | (secret) | The agent's door, that writes changes: /mcp/<WRITER_TOKEN> |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Starters · **Languages:** TypeScript

[View on Railway →](https://railway.com/deploy/blank-template)
