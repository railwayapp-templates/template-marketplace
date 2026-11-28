# Deploy PeerTube Video Platform on Railway

PeerTube video hosting with HLS transcoding, PostgreSQL and Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/peertube-video-platform)

## About

PeerTube is a free, federated video platform. You upload videos, it transcodes them to adaptive HLS streams, and visitors watch them in the browser. Channels, playlists, comments and subscriptions work across the fediverse, so other PeerTube servers and Mastodon users can follow your channels.

The template runs the official PeerTube v8.3.2 image with PostgreSQL 17 and Redis 8, each pinned by digest. PeerTube is the only public service and serves the web app, API, ActivityPub and video files itself. Videos, thumbnails and plugins live on a 5 GB volume, PostgreSQL on its own 5 GB volume, and Redis keeps PeerTube's transcoding queue in an append-only file on a 1 GB volume, so queued jobs survive restarts. On the first boot PeerTube creates a `root` administrator with a generated password that you copy from the PeerTube service variables. Registration is closed until you open it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PostgreSQL | `postgres:17.12-alpine@sha256:526f86d93c6ea08fd3f1fe5605650cacc781b2c6013169a0ad8f42c7d3d84f32` | Database |
| Redis | `redis:8.10.3-alpine@sha256:7958cfbb9d152f87dadfbc89f1b0b15938f0b81ff8982feb327476f4911935c3` | Database |
| PeerTube | `chocobozzz/peertube:v8.3.2@sha256:5a3ed8a8af8649b340f9494eea2bd55a1a94255c51257ad5fa0452d576ee98ea` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | PostgreSQL | peertube | Database PeerTube uses. |
| `POSTGRES_USER` | PostgreSQL | (secret) | Database owner PeerTube connects as. |
| `POSTGRES_PASSWORD` | PostgreSQL | (secret) | Generated database password. |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password. Redis keeps PeerTube's job queues on its volume. |
| `PORT` | PeerTube | 9000 | Port Railway routes public traffic and health checks to. |
| `PEERTUBE_DB_SSL` | PeerTube | false | Private networking needs no TLS to PostgreSQL. |
| `PEERTUBE_SECRET` | PeerTube | (secret) | Generated server secret. Keep it unchanged after the first boot. |
| `PEERTUBE_DB_NAME` | PeerTube | - | Referenced PostgreSQL database name. |
| `PEERTUBE_DB_PORT` | PeerTube | 5432 | PostgreSQL port. |
| `PEERTUBE_REDIS_AUTH` | PeerTube | - | Referenced Redis password. |
| `PEERTUBE_REDIS_PORT` | PeerTube | 6379 | Redis port. |
| `PEERTUBE_ADMIN_EMAIL` | PeerTube | - | Required. Email address of the root administrator account. |
| `PEERTUBE_DB_HOSTNAME` | PeerTube | - | Private PostgreSQL address. |
| `PEERTUBE_DB_PASSWORD` | PeerTube | (secret) | Referenced PostgreSQL password. |
| `PEERTUBE_DB_USERNAME` | PeerTube | (secret) | Referenced PostgreSQL user. |
| `PEERTUBE_LISTEN_PORT` | PeerTube | 9000 | PeerTube's own listen port; must equal PORT. |
| `PEERTUBE_TRUST_PROXY` | PeerTube | ["0.0.0.0/1","128.0.0.0/1","::/1","8000::/1"] | Trust Railway's edge for client addresses, so rate limits and view counts see each visitor. |
| `PEERTUBE_REDIS_HOSTNAME` | PeerTube | - | Private Redis address. |
| `PEERTUBE_WEBSERVER_PORT` | PeerTube | 443 | Public HTTPS port at Railway's edge. |
| `PEERTUBE_LISTEN_HOSTNAME` | PeerTube | :: | Listen on every IPv4 and IPv6 address. |
| `PEERTUBE_WEBSERVER_HTTPS` | PeerTube | true | Visitors and federated servers reach the instance over HTTPS. |
| `PT_INITIAL_ROOT_PASSWORD` | PeerTube | (secret) | Generated password for the root account, used on the first boot only. Change it after signing in. |
| `PEERTUBE_WEBSERVER_HOSTNAME` | PeerTube | - | Public domain of the instance, used in every federated ID. Permanent after the first boot. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -ec "printf %s 'IyEvYmluL3NoCiMgUmVkaXMgZm9yIFBlZXJUdWJlJ3Mgam9iIHF1ZXVlcyAoQnVsbE1RKS4gSm9icyBzdWNoIGFzIHRyYW5zY29kaW5nIG11c3QKIyBzdXJ2aXZlIGEgcmVzdGFydCwgc28gUmVkaXMgYXBwZW5kcyBldmVyeSB3cml0ZSB0byBhIGZpbGUgb24gdGhlIFJhaWx3YXkKIyB2b2x1bWUgYW5kIG5ldmVyIGV2aWN0cyBrZXlzLiBUaGUgcGFzc3dvcmQgcmVhY2hlcyBSZWRpcyB0aHJvdWdoIGEgMDYwMAojIGNvbmZpZyBmaWxlIHJhdGhlciB0aGFuIGl0cyBhcmd1bWVudCBsaXN0LgojCiMgVGhlIGRhdGEgbGl2ZXMgaW4gL2RhdGEvcmVkaXMsIGEgY2hpbGQgb2YgdGhlIHZvbHVtZTogYSBmcmVzaCBSYWlsd2F5IHZvbHVtZQojIGhvbGRzIGxvc3QrZm91bmQsIGFuZCB0aGUgaW1hZ2UncyBlbnRyeXBvaW50IHRoZW4gcmVmdXNlcyB0byBmaXggb3duZXJzaGlwCiMgb2YgdGhlIHZvbHVtZSByb290LCBzbyBSZWRpcyBjb3VsZCBub3QgY3JlYXRlIGl0cyBhcHBlbmQtb25seSBkaXJlY3RvcnkuCiMgVGhlIGltYWdlJ3Mgb3duIGVudHJ5cG9pbnQgc3RpbGwgZHJvcHMgcHJpdmlsZWdlcyB0byB0aGUgcmVkaXMgdXNlci4Kc2V0IC1ldQoKZmFpbCgpIHsgZWNobyAicmVkaXMtc3RhcnQ6ICQqIiA+JjI7IGV4aXQgNjQ7IH0KClsgLW4gIiR7UkVESVNfUEFTU1dPUkQ6LX0iIF0gfHwgZmFpbCAiUkVESVNfUEFTU1dPUkQgaXMgcmVxdWlyZWQiCmNhc2UgIiR7UkVESVNfUEFTU1dPUkR9IiBpbiAqWyFBLVphLXowLTldKikgZmFpbCAiUkVESVNfUEFTU1dPUkQgbWF5IGNvbnRhaW4gb25seSBsZXR0ZXJzIGFuZCBkaWdpdHMiIDs7IGVzYWMKWyAiJHsjUkVESVNfUEFTU1dPUkR9IiAtZ2UgMTYgXSB8fCBmYWlsICJSRURJU19QQVNTV09SRCBtdXN0IGhhdmUgMTYgb3IgbW9yZSBjaGFyYWN0ZXJzIgpbICIkKGlkIC11KSIgPSAwIF0gfHwgZmFpbCAibXVzdCBzdGFydCBhcyByb290IHRvIHByZXBhcmUgL2RhdGEgKHRoZSBpbWFnZSBkZWZhdWx0KSIKCnVtYXNrIDA3NwojIEEgcmVzdGFydCBvZiB0aGUgc2FtZSBjb250YWluZXIgZmluZHMgdGhlIHByZXZpb3VzIGZpbGUsIG93bmVkIGJ5IHJlZGlzOwojIGluIHN0aWNreSAvdG1wIHRoZSBrZXJuZWwgcmVmdXNlcyByb290IGFuIE9fQ1JFQVQgb24gaXQgKHByb3RlY3RlZF9yZWd1bGFyKS4Kcm0gLWYgL3RtcC9yZWRpcy1hdXRoLmNvbmYKcHJpbnRmICdyZXF1aXJlcGFzcyAlc1xuJyAiJHtSRURJU19QQVNTV09SRH0iID4vdG1wL3JlZGlzLWF1dGguY29uZgpjaG93biByZWRpczpyZWRpcyAvdG1wL3JlZGlzLWF1dGguY29uZgp1bnNldCBSRURJU19QQVNTV09SRAoKbWtkaXIgLXAgL2RhdGEvcmVkaXMKY2hvd24gLVIgcmVkaXM6cmVkaXMgL2RhdGEvcmVkaXMKY2htb2QgMDcwMCAvZGF0YS9yZWRpcwpjZCAvZGF0YS9yZWRpcwpleGVjIGRvY2tlci1lbnRyeXBvaW50LnNoIHJlZGlzLXNlcnZlciAvdG1wL3JlZGlzLWF1dGguY29uZiBcCiAgLS1kaXIgL2RhdGEvcmVkaXMgLS1hcHBlbmRvbmx5IHllcyAtLWFwcGVuZGZzeW5jIGV2ZXJ5c2VjIC0tc2F2ZSAnJyBcCiAgLS1tYXhtZW1vcnktcG9saWN5IG5vZXZpY3Rpb24gLS1wb3J0IDYzNzkK' | base64 -d >/tmp/redis-start.sh; exec /bin/sh /tmp/redis-start.sh"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -ec "printf %s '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' | base64 -d | gunzip >/tmp/peertube-start.cjs; exec node /tmp/peertube-start.cjs"`
- **Healthcheck:** `/api/v1/ping`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/peertube-video-platform)
