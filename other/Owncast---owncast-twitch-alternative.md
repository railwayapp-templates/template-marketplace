# Deploy Owncast on Railway

Stream from OBS to your own site with live chat and no platform rules.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/owncast-twitch-alternative)

## About

![Owncast logo](https://raw.githubusercontent.com/owncast/owncast/v0.2.5/static/img/logo.png)

Owncast is an open source, self-hosted **live video streaming and chat server**, an independent alternative to Twitch and YouTube Live. You point OBS, Streamlabs, ffmpeg or any RTMP encoder at your own server, and Owncast turns the feed into HLS video, serves a web player with a live chat room, and gives you an admin dashboard for moderation and settings. It is MIT-licensed, has about 11,700 GitHub stars, and is a single Go binary with an embedded database, so one service is enough. This template runs the official `owncast/owncast` image on Railway with a persistent volume, an HTTPS domain for viewers and a TCP proxy for RTMP ingest. The admin password and stream key are generated for every deploy, so the well-known defaults never work. Hosting starts around $5–15/month, plus bandwidth for each viewer.

---

Running your own stream means nobody else decides who can watch, what you can say or how the chat is moderated. There is no platform cut, no algorithm and no ads unless you add them. Owncast handles the pieces that make that practical: transcoding, a player that works on phones and TVs, chat with moderation tools, and a public page with your name, logo and links.

**How video flows.** Your encoder pushes one RTMP stream to the TCP proxy. Owncast uses ffmpeg to cut it into HLS segments, optionally in several quality levels, and viewers' browsers download those segments over HTTPS. Segments roll over continuously, so the volume doesn't fill up.

**CPU and bitrates.** Every extra quality level is another ffmpeg encode. One output at your source bitrate, or passthrough with no re-encoding, keeps CPU use low. Add 480p or 720p variants only if viewers need them.

**Bandwidth is the real cost.** Each viewer downloads the whole stream. A 3 Mbps stream is about 1.35 GB per viewer per hour, which is roughly $0.07 per viewer-hour at Railway's $0.05 per GB egress rate. For large audiences, Owncast can store segments in S3-compatible storage behind a CDN instead.

**Moderation built in.** Moderators can hide messages and ban users or IP addresses from the chat, and you can ask viewers to sign in before chatting with IndieAuth or a Fediverse account.

**Offline page.** When you aren't live, the page shows your offline message, social links and a follow button, so visitors know when to come back.

**Fediverse and integrations.** Owncast can join the Fediverse so Mastodon users follow you and get notified when you go live. Webhooks, chat bots and external actions connect it to Discord, alerts and custom tools.

Typical cost: **~$5–15/month** on Railway for the server at small scale, plus bandwidth that grows with viewers. Twitch and YouTube are free to stream on but set the rules and take a share of revenue.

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

[View on Railway →](https://railway.com/deploy/owncast-twitch-alternative)
