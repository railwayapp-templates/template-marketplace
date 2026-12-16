# Deploy PeerTube Video Platform on Railway

PeerTube video hosting with HLS transcoding, PostgreSQL and Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/peertube-video-platform)

## About

PeerTube is a free, federated video platform. You upload videos, it transcodes them to adaptive HLS streams, and visitors watch them in the browser. Channels, playlists, comments and subscriptions work across the fediverse, so other PeerTube servers and Mastodon users can follow your channels.

The template runs the official PeerTube v9.0.1 image with PostgreSQL 17 and Redis 8, each pinned by digest. PeerTube is the only public service and serves the web app, API, ActivityPub and video files itself. Videos, thumbnails and plugins live on a 5 GB volume, PostgreSQL on its own 5 GB volume, and Redis keeps PeerTube's transcoding queue in an append-only file on a 1 GB volume, so queued jobs survive restarts. On the first boot PeerTube creates a `root` administrator with a generated password that you copy from the PeerTube service variables. Registration is closed until you open it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PostgreSQL | `postgres:17.12-alpine@sha256:69bacad2d537e24ac7f3e54cf875c3f0c2e8a985a40db3f63d27ab777748cd67` | Database |
| Redis | `redis:8.10.5-alpine@sha256:2a58d42216369bf49c5054fd0c6dd01586c1805f84af3ec93a3bcb88f8d119cd` | Database |
| PeerTube | `chocobozzz/peertube:v9.0.1@sha256:076f243b0b9af758fa0020affd3ebb94f9c0cda026724985b4b15469a763c7c5` | Web service |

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
