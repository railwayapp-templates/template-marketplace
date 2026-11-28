# Deploy Gollum on Railway

Git-powered wiki with Markdown pages and a browser editor

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gollum)

## About

[Gollum](https://github.com/gollum/gollum) is a simple wiki built on Git: every page is a Markdown (or AsciiDoc, Org, RST...) file in a Git repository, with full history, diffs and a browser editor.

This template runs the official `gollumwiki/gollum:6` image on port 8080 with a volume at `/wiki`, where the Git repository of your pages lives. Gollum has no accounts of its own, so the start command adds HTTP basic auth to every page: sign in as `admin` with the password in the service's `GOLLUM_PASSWORD` variable (generated at deploy). `/healthz` stays open for the health check. After signing in, create the Home page and start writing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Gollum | `gollumwiki/gollum:6` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `GOLLUM_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'cd /wiki && printf "%s\n" "module Precious" " class App < Sinatra::Base" "  use(Class.new(Rack::Auth::Basic) { def call(env); env[%q(PATH_INFO)] == %q(/healthz) ? [200, {}, [%q(ok)]] : super; end }, %q(Wiki)) { |u, p| u == %q(admin) && p == ENV[%q(GOLLUM_PASSWORD)] }" " end" "end" > /tmp/auth.rb && exec /docker-run.sh --host 0.0.0.0 --port 8080 --config /tmp/auth.rb'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/wiki`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/gollum)
