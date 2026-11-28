# Deploy Focalboard on Railway

Self-hosted project and task boards, an alternative to Trello and Notion

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/focalboard-1)

## About

[Focalboard](https://github.com/mattermost-community/focalboard) is an open-source, self-hosted project management tool with kanban boards, tables, galleries and calendars.

This template runs the `mattermost/focalboard` image with a persistent volume at `/opt/focalboard/data`, so boards and uploaded files survive redeploys. The data is stored in a built-in SQLite database. On first visit register the first account; it becomes the administrator. Note that the upstream project is community-maintained and its published image has not been updated recently.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Focalboard | `mattermost/focalboard:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/focalboard/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/focalboard-1)
