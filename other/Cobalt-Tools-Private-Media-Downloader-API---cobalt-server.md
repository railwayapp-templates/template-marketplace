# Deploy Cobalt Tools | Private Media Downloader API on Railway

Cobalt media downloader API on a pinned release, locked with your key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cobalt-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/cobalt-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=cobalt-server)

[Cobalt](https://github.com/imputnet/cobalt) is an open-source media downloader: paste a link to a post or video and get the file back, with no ads and no tracking. This template runs your own Cobalt processing instance on a pinned release, locked with an access key that only you hold.

The stack is one service: the Cobalt API.

- **Locked to you.** Every download request needs the `COBALT_API_KEY` generated at deploy time. Without it the instance refuses to work, so a stranger who finds the URL can't run downloads on your bandwidth bill.
- **A pinned release.** Cobalt runs a fixed version, so a redeploy never pulls in an untested upgrade.
- **Works with the cobalt.tools site.** Point the official web app at your instance and use it as before, now processed by your own server.
- **Small.** About 170 MB of memory, so it fits the Free plan.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Cobalt | `ghcr.io/two-workspaces/cobalt:24e364d` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 9000 | Port Cobalt listens on - leave as is |
| `API_URL` | - | Public URL of this instance, used in download links - set it to your custom domain when you add one |
| `API_PORT` | 9000 | Same port, the variable Cobalt reads - leave as is |
| `COBALT_API_KEY` | (secret) | Access key every request needs - auto-generated, paste it into cobalt.tools under Settings > Instances |
| `DURATION_LIMIT` | 10800 | Longest video Cobalt will process, in seconds (3 hours) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/cobalt-server)
