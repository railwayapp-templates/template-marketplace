# Deploy blank on Railway

A blank page Claude builds into an app, one change you approve at a time

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/blank-template)

## About

blank is a page with nothing on it yet, made on [catboat](https://github.com/blueshed/catboat) (Bun and SQLite). Give Claude its way in, and ask it what it can make: a shopping list, a task board, whatever you need. Each change Claude writes waits on the page for you to try on a copy, and to approve.

Railway runs [blueshed/blank](https://github.com/blueshed/blank) as one Bun service. It generates your
secrets and keeps your SQLite store and uploads on a volume at `/data`. On the Free plan the service
sleeps when idle and wakes on the next visit.

### First sign-in

1. Sign in to Railway and click **Deploy**. Leave the variables as they are.
2. Once the service is running, open **blank → Variables** and copy the value of `ROOT_TOKEN`.
3. Open the service’s public domain. In the address bar, put `/in/` after the domain, paste the
   token after it and press Enter. This signs you in as the first member.

Keep that link private. Blank shows you a separate command to give Claude access. Use the avatar
menu to invite other people.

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
