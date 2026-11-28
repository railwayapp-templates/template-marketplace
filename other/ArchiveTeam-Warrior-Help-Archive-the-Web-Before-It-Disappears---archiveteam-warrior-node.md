# Deploy ArchiveTeam Warrior | Help Archive the Web Before It Disappears on Railway

ArchiveTeam Warrior: archive at-risk sites to the Internet Archive

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/archiveteam-warrior-node)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/archiveteam-warrior-node?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=archiveteam-warrior-node)

The [ArchiveTeam Warrior](https://wiki.archiveteam.org/index.php/ArchiveTeam_Warrior) is the official volunteer client of [ArchiveTeam](https://archiveteam.org/), the group that saves websites before they shut down or delete their content. Your Warrior asks ArchiveTeam's tracker for work, downloads pages, posts and media from the site being rescued, and uploads them so they end up in the Internet Archive's Wayback Machine. This template runs the official image always-on, with a password-protected dashboard and your nickname on the public leaderboard.

One service, no database. The official `warrior-dockerfile` image runs the Warrior and each project's grab tools in the same container, with no Docker daemon needed. The Warrior keeps its own code and projects up to date; a redeploy starts fresh and installs the current project again in a few seconds.

The dashboard on your Railway domain shows what it is working on, live logs and your totals. It sits behind `HTTP_USERNAME` and `HTTP_PASSWORD`, so strangers can't change your settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Warrior | `ghcr.io/two-workspaces/archiveteam-warrior:447c9ee` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8001 | Port of the Warrior dashboard - leave as is |
| `DOWNLOADER` | - | Your nickname on the ArchiveTeam leaderboards (tracker.archiveteam.org). No spaces or emails. |
| `HTTP_PASSWORD` | (secret) | Password for the Warrior web dashboard - without it anyone with the URL could change your settings |
| `HTTP_USERNAME` | (secret) | Username for the Warrior web dashboard |
| `CONCURRENT_ITEMS` | 2 | Items worked on at once (1-6). More uses more RAM and bandwidth. |
| `SELECTED_PROJECT` | auto | auto lets ArchiveTeam point your Warrior at the most urgent project. Or name one, e.g. reddit or telegram. |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/archiveteam-warrior-node)
