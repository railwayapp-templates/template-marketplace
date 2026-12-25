# Deploy Mail-Archiver on Railway

Email archive: search, back up and restore IMAP and Microsoft 365 mail

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mail-archiver-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mail-archiver-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=mail-archiver-server)

[Mail-Archiver](https://github.com/s1t5/mail-archiver) is an open-source email archive: it copies the mail of your IMAP and Microsoft 365 accounts into its own database, keeps it when the original is deleted, and lets you search, read, export and restore it from the browser. This template runs the official image, pinned to release 2612.1, with a private Postgres, and generates every secret.

- **No default login.** Upstream ships with a password that is printed in its documentation. Here one is generated for your deployment, Mail-Archiver asks you to replace it at the first sign-in, and there is no public sign-up.
- **Mailbox passwords are encrypted.** Mail-Archiver can encrypt the stored passwords of your mailboxes with a key kept outside the database, but starts without one. Here the key is generated, and the service won't start with a different key than the one it was set up with.
- **Fits a 1 GB service.** Big attachments are what makes Mail-Archiver run out of memory. The template sizes .NET, the export batches and the number of messages opened at once to the memory limit of the service. More memory means more at once.
- **Real visitor addresses.** Mail-Archiver allows five sign-in attempts in ten minutes per address. Behind Railway's proxy that would count everybody as one; here each visitor is counted, and an address made up by the sender is ignored.
- **Nothing private in the logs.** Upstream logs the subject, sender and recipients of each archived message. Here those parts of the app only log problems.
- **A clear page instead of a crash loop.** With too little memory, a missing volume, a wrong variable, a changed key or a database that refuses the password, the domain says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Mail-Archiver | `ghcr.io/two-workspaces/mail-archiver-server:831636b` | Web service |
| Postgres | `postgres:17.12-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Mail-Archiver | 8080 | Port Mail-Archiver listens on; the public domain points here. Leave as is. |
| `Authentication__Password` | Mail-Archiver | (secret) | Generated password for the first sign-in. Mail-Archiver then asks you to choose your own; this one stops working. |
| `Authentication__Username` | Mail-Archiver | (secret) | Name you sign in with; the account is created on the first boot. A new name here later creates another administrator, which is the way back in after a lost password. |
| `MailSync__IntervalMinutes` | Mail-Archiver | 15 | Minutes between two checks of every mailbox. Each mailbox can have its own interval in the app. |
| `TimeZone__DisplayTimeZoneId` | Mail-Archiver | Etc/UTC | Time zone for the dates shown, for example Europe/Berlin or America/New_York. |
| `Security__CredentialEncryptionKey` | Mail-Archiver | (secret) | Generated key that encrypts the mailbox passwords in the database. Keep a copy and don't change it. |
| `ConnectionStrings__DefaultConnection` | Mail-Archiver | - | Postgres on the private network; leave as is. |
| `POSTGRES_DB` | Postgres | mailarchiver | Database name; leave as is. |
| `DATABASE_URL` | Postgres | - | Connection URL on the private network; leave as is. |
| `POSTGRES_USER` | Postgres | (secret) | Database user; leave as is. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. Set when the volume is empty; changing it here later doesn't change the database. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB -c max_wal_size=256MB'`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/mail-archiver-server)
