# Deploy Jellyfin | Media Server with Browser Uploads, Plex Alternative on Railway

Stream your movies, shows and music. Upload in the browser, no open wizard

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/jellyfin-media)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/jellyfin-media?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=jellyfin-media)

[Jellyfin](https://jellyfin.org/) is the free, open-source media server: your own movies, shows and music, streamed to a browser, phone or TV, with no account on anyone else's service. This template adds the two things a cloud host needs that stock Jellyfin leaves out: a way to get files onto the server, and an admin account that exists before the site goes public.

One service and one volume. Inside are Jellyfin, [dufs](https://github.com/sigoden/dufs) at `/upload`, and Caddy in front of both.

- **Upload from the browser.** Jellyfin has no upload feature, and a Railway volume has no SFTP. Open `/upload`, drop files into `movies`, `shows` or `music`, and Jellyfin picks them up.
- **No open setup wizard.** A fresh Jellyfin hands its wizard, and the admin account, to whoever opens the URL first. Here the wizard is finished before the public port opens, with the login `admin` and a generated password.
- **Libraries ready.** Movies, Shows and Music are created and watch their folders for new files.
- **Real visitor addresses.** The proxy is configured so Jellyfin sees each visitor's address, instead of treating everyone as being on its local network.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Jellyfin | [two-workspaces/jellyfin-media](https://github.com/two-workspaces/jellyfin-media) (root: /) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the service listens on - leave as is |
| `JELLYFIN_ADMIN_PASSWORD` | (secret) | Password for the 'admin' login in Jellyfin (first boot only) and at /upload (every boot) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/jellyfin-media)
