# Deploy overstoryd on Railway

Run your own Story community: shared pages with history and access control.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/overstoryd)

## About

overstoryd is the community host for Story, an app for writing and organizing shared trees of pages on the Mac and iPhone. It keeps a community's trees, their full history and who may read or edit them, and it serves public pages on the web. People join a community with an invitation link.

The template runs one service from the `ghcr.io/jxe/overstoryd` image, with a volume at `/data` and a Railway domain. You choose two handles: your community's (such as `garden`) and your own (such as `alice`). When the deploy finishes, the Deploy Logs show a founder link that only you can see. Open it in Story on a Mac. Story creates your identity and claims the community, and you become its administrator. From then on you invite people from Story's share sheet. Running it means keeping the domain stable, turning on volume backups, and redeploying to update.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| jxe/overstoryd:latest | `ghcr.io/jxe/overstoryd:latest` | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `OVERSTORYD_FOUNDER_CODE` | This a secret code generated as part of deploying that will let you become the first user. |
| `OVERSTORYD_COMMUNITY_HANDLE` | The name of your community (lowercase letters, digits, hyphens) |
| `OVERSTORYD_FIRST_WRITER_HANDLE` | Your own handle, such as alice. |

## Configuration

- **Healthcheck:** `/.overstory/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/overstoryd)
