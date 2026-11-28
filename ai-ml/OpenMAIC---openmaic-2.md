# Deploy OpenMAIC on Railway

AI classroom for any topic: slides, narration, quizzes. Your access code.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openmaic-2)

## About

OpenMAIC is an AI classroom: give it a topic and its agents write the lesson, the slides and the quizzes, then teach it. This template adds the PostgreSQL it needs and an access code.

![OpenMAIC: an AI classroom that teaches the lesson it wrote](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@b801a64/openmaic/banner.png)

You get OpenMAIC 1.4.1 on its own private Postgres, which keeps your courses and learner progress. Choose an access code on the deploy form, open the URL and type it in, then connect a model in Settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openmaic | [mikedepo/OpenMAIC](https://github.com/mikedepo/OpenMAIC) (branch: railway-deploy) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | openmaic | 3000 | - |
| `ACCESS_CODE` | openmaic | - | The code everyone types once to open your classroom. It is the only lock on this deployment: without it, anyone with the URL can read, edit and delete your courses. Letters, digits, dot, underscore and hyphen only. You can change it later in this service's Variables. |
| `DATABASE_URL` | openmaic | - | The bundled PostgreSQL. OpenMAIC refuses to start without a database. |
| `OWNER_SINGLE_USER` | openmaic | (secret) | - |
| `OPENMAIC_SECRET_KEY` | openmaic | (secret) | Encrypts the AI provider keys you save in the app settings. Generated for you. Keep it with a backup of the database: saved keys cannot be read without it. |
| `TRUST_PROXY_HEADERS` | openmaic | true | - |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |

## Configuration

- **Start command:** `/bin/sh -c "echo IyEvYmluL3NoCiMgU3RhcnQgT3Blbk1BSUMgb24gUmFpbHdheS4gUnVucyBhcyByb290IChSQUlMV0FZX1JVTl9VSUQ9MCkgc28gaXQgY2FuIHRha2UgdGhlCiMgdm9sdW1lIGF0IC9hcHAvZGF0YSwgd2hpY2ggUmFpbHdheSBjcmVhdGVzIG93bmVkIGJ5IHJvb3QsIHRoZW4gZHJvcHMgdG8gdGhlCiMgaW1hZ2UncyBvd24gbmV4dGpzIHVzZXIgKHVpZCAxMDAxKSB0byBydW4gdGhlIHNlcnZlci4KIyBUaGUgdGVtcGxhdGUncyBzdGFydCBjb21tYW5kIGlzIHRoaXMgZmlsZSBiYXNlNjQtZW5jb2RlZCAoc2VlIHRlbXBsYXRlLm1kIGZvcgojIGhvdyB0byByZWJ1aWxkIGl0KS4KCiMgT3Blbk1BSUMgcmVmdXNlcyB0byBzdGFydCB3aGVuIEFDQ0VTU19DT0RFIGlzIG91dHNpZGUgW0EtWmEtejAtOS5fLV17MSwxMjh9LgojIEEgZmFpbGVkIGRlcGxveSBpcyB3b3JzZSBmb3IgdGhlIG93bmVyIHRoYW4gdGhlIHNhbWUgY29kZSB3aXRoIHRoZSBzdHJheQojIGNoYXJhY3RlcnMgcmVtb3ZlZCwgc28gY2xlYW4gaXQgYW5kIHNheSB3aGF0IGhhcHBlbmVkLiBUaGUgY29kZSBpdHNlbGYgaXMKIyBuZXZlciBwcmludGVkLgpDT0RFPSQocHJpbnRmICVzICIke0FDQ0VTU19DT0RFOi19IiB8IHRyIC1jZCAnQS1aYS16MC05Ll8tJyB8IGN1dCAtYzEtMTI4KQppZiBbIC16ICIkQ09ERSIgXTsgdGhlbgogIENPREU9JCh0ciAtY2QgJ2EtekEtWjAtOScgPCAvZGV2L3VyYW5kb20gfCBoZWFkIC1jIDI0KQogIGVjaG8gIltzZXR1cF0gQUNDRVNTX0NPREUgd2FzIGVtcHR5IG9yIGhhZCBubyB1c2FibGUgY2hhcmFjdGVycy4gQSByYW5kb20gb25lIHdhcyBnZW5lcmF0ZWQsIHNvIG5vYm9keSBjYW4gb3BlbiB0aGlzIGRlcGxveW1lbnQgeWV0OiBzZXQgQUNDRVNTX0NPREUgaW4gdGhlIFZhcmlhYmxlcyB0YWIgYW5kIHJlZGVwbG95LiIKZWxpZiBbICIkQ09ERSIgIT0gIiRBQ0NFU1NfQ09ERSIgXTsgdGhlbgogIGVjaG8gIltzZXR1cF0gQUNDRVNTX0NPREUgaGVsZCBjaGFyYWN0ZXJzIE9wZW5NQUlDIHJlamVjdHMsIGFuZCB0aGV5IHdlcmUgcmVtb3ZlZC4gQWxsb3dlZDogbGV0dGVycywgZGlnaXRzLCBkb3QsIHVuZGVyc2NvcmUgYW5kIGh5cGhlbi4iCmZpCmV4cG9ydCBBQ0NFU1NfQ09ERT0iJENPREUiCgojIEEgbmV3IFJhaWx3YXkgdm9sdW1lIGlzIG93bmVkIGJ5IHJvb3QgYW5kIGhvbGRzIGxvc3QrZm91bmQsIGJ1dCB0aGUgc2VydmVyCiMgd3JpdGVzIHVwbG9hZGVkIG1hdGVyaWFscyBhbmQgaXRzIGluc3RhbmNlIGtleSBoZXJlIGFzIG5leHRqcy4Kcm1kaXIgL2FwcC9kYXRhL2xvc3QrZm91bmQgMj4vZGV2L251bGwKY2hvd24gLVIgbmV4dGpzOm5vZGVqcyAvYXBwL2RhdGEKCmV4ZWMgc3UgbmV4dGpzIC1zIC9iaW4vc2ggLWMgJ25vZGUgc2VydmVyLmpzJwo= | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh"`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** TypeScript, MDX, JavaScript, CSS, HTML, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/openmaic-2)
