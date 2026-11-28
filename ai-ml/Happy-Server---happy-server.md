# Deploy Happy Server on Railway

Self-hosted relay for Happy, the mobile client for Claude Code and Codex

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/happy-server)

## About

[Happy](https://github.com/slopus/happy) lets you run Claude Code and Codex sessions on your computer and control them from your phone, the web or desktop, with end-to-end encryption. Happy Server is the relay and sync backend between the `happy` CLI on your machine and the Happy apps. This template runs your own copy instead of the public Happy Cloud.

This template builds the official production server (`Dockerfile.server`, the Rust server) from the repository and runs it next to a private Postgres:

- Happy Server on port 3000 with a public domain
- Postgres with a persistent volume, reachable only over the private network
- Database migrations run in a pre-deploy step on every deploy
- A persistent volume at /data for uploaded files (no S3 needed)
- HANDY_MASTER_SECRET generated per deployment

The first build compiles the Rust server and takes several minutes.

**After deploy:**

1. Open https://YOUR-RAILWAY-DOMAIN/health; it should return {"status":"ok"}.
2. On your computer, point the CLI at your server: set `HAPPY_SERVER_URL=https://YOUR-RAILWAY-DOMAIN` (or `serverUrl` in `~/.happy/settings.json`), then run `happy` or `happy daemon start` and pair as usual.
3. In the Happy app, open Settings, set the Custom Server URL to `https://YOUR-RAILWAY-DOMAIN`, then sign in or pair.
4. Session content is end-to-end encrypted on your devices; the server stores ciphertext.
5. Optional: voice needs ELEVENLABS_API_KEY, and GitHub login needs the GITHUB_* variables described in the upstream docs.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Happy Server | [slopus/happy](https://github.com/slopus/happy) (branch: main) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Happy Server | 3000 | Port the server listens on; the public domain targets it. |
| `DATA_DIR` | Happy Server | /data | Local file storage (avatars, uploads) on the volume, used because no S3 is configured. |
| `PUBLIC_URL` | Happy Server | - | Public base URL used in upload links. |
| `DATABASE_URL` | Happy Server | - | Postgres connection string (private network). |
| `HAPPY_WORKERS` | Happy Server | 2 | Worker threads. Raise it on bigger instances. |
| `METRICS_ENABLED` | Happy Server | false | Disables the separate Prometheus metrics port. |
| `HANDY_MASTER_SECRET` | Happy Server | (secret) | Master key for auth tokens and server-side encryption. Generated per deployment; never change it after users sign in. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Swift, Kotlin, TypeScript, Rust, JavaScript, Python, HTML, Shell, Lean, C, CSS, Dockerfile, Go, PLpgSQL, Java, C#, C++, Scala, PHP, PowerShell, Haskell, Ruby, HCL, Dart, Objective-C, SCSS, Perl, R, Nim, Less, Zig, Elixir, CMake, Lua, Erlang, Makefile, ShellSession

[View on Railway →](https://railway.com/deploy/happy-server)
