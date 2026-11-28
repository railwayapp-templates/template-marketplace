# Deploy Owncast on Railway

Self-host a live video page with chat for events, classes and creators.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/owncast-live-streaming)

## About

![Owncast logo](https://raw.githubusercontent.com/owncast/owncast/v0.2.5/static/img/logo.png)

Owncast lets you run **your own live streaming website**: a video player, a real-time chat and a branded page, all on a domain you control. Stream to it from OBS Studio, Streamlabs, vMix, a hardware encoder or ffmpeg over RTMP, and Owncast converts the feed to HLS so it plays in any browser, on phones and on smart TVs. It's open source under the MIT license, has about 11,700 GitHub stars, and runs as one small Go program with an embedded database. That makes it a good fit for events, classes, church services, company broadcasts and creators who want a stream page without a platform in the middle. This template deploys the official Owncast image on Railway with a volume for its data, an HTTPS domain for viewers and a TCP proxy for your encoder. The admin password and stream key are random for every deploy. Expect about $5–15/month for the server, plus bandwidth that grows with your audience.

---

Most live video ends up on a big platform because it's easy. The trade-off is that the platform owns the page, the chat, the recommendations and the rules. Owncast gives you the same basics on your own site: a player that adapts to the viewer's connection, a chat room with moderation, a page with your name, description and links, and an admin dashboard to run it all.

**From encoder to viewer.** Your encoder sends a single RTMP feed. Owncast hands it to ffmpeg, which slices it into short HLS segments, optionally at several resolutions, and viewers fetch those segments over HTTPS. Only the latest few seconds are kept, so storage stays small no matter how long you stream.

**Planning bandwidth.** Video is heavy. Each viewer pulls the full stream, so a 3 Mbps stream uses about 1.35 GB per viewer each hour. At Railway's $0.05 per GB egress, that's around $0.07 per viewer-hour; 50 viewers for a two-hour event is about $7. For bigger audiences, Owncast can push segments to S3-compatible storage served through a CDN.

**Keeping CPU low.** Every extra quality level means another encode. Start with one output at your source resolution, or passthrough with no re-encoding, and add lower renditions only if viewers on slow connections need them.

**Chat that you moderate.** You choose the chat rules. Moderators can hide messages and ban users or IP addresses, and you can require viewers to sign in with IndieAuth or a Fediverse account before they chat.

**Reach beyond your site.** Owncast can act as a Fediverse account, so Mastodon users can follow your stream and get a notification when you go live. You can also list your server in the public Owncast directory.

Typical cost: **~$5–15/month** on Railway for the server at small scale, plus about $0.05 per GB of viewer traffic. There are no per-viewer licence fees and no platform cut of donations or sales.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| owncast | [gridalpha/owncast-railway](https://github.com/gridalpha/owncast-railway) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | HTTP port for player, chat and admin |
| `OWNCAST_RTMP_PORT` | 1935 | Container port for RTMP ingest |
| `OWNCAST_SERVER_URL` | - | Public URL Owncast advertises |
| `OWNCAST_STREAM_KEY` | - | Stream key your encoder uses |
| `OWNCAST_ADMIN_PASSWORD` | (secret) | Password for the admin user |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 1935
- **Volume:** `/app/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/owncast-live-streaming)
