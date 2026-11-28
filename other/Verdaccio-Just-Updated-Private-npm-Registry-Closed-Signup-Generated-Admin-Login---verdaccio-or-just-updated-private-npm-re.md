# Deploy Verdaccio | (Just Updated) Private npm Registry, Closed Signup, Generated Admin Login on Railway

Verdaccio private npm registry and proxy cache, generated admin login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/verdaccio-or-just-updated-private-npm-re)

## About

**Built for an LLM agent to deploy and use.** There is nothing to fill in: the admin password is generated at deploy time, self-registration is off, every package needs a login, the contract below lists every URL and variable name, and one working script logs in, publishes a package and installs it back.

Verdaccio is a lightweight private npm registry and proxy cache: publish your internal packages, and cache everything else from registry.npmjs.org so installs are fast and repeatable. This template runs Verdaccio 7 with a small wrapper that creates the admin login and closes the registry, and keeps the package store on a Railway volume so published packages survive redeploys.

This template runs one service, built from the official **verdaccio/verdaccio** `7.0.2` image (pinned by digest) in the public wrapper [bon5co/verdaccio-railway](https://github.com/bon5co/verdaccio-railway), with the volume at `/verdaccio/storage`. The stock image lets anyone on the internet register an account and publish; this one does not. The htpasswd file is rewritten at every boot with a single `admin` user whose password is `VERDACCIO_ADMIN_PASSWORD`, self-registration is disabled (`max_users: -1`), and read, publish and unpublish all require a login, so a public URL does not turn into an open package host. Unknown packages are fetched from registry.npmjs.org and cached on the volume. The entrypoint runs as root only to fix ownership of the root-owned Railway volume, then drops to the `verdaccio` user. It listens on the Railway port on IPv4 and IPv6, so other services in the project reach it over the private network.

### Agent contract

- Public URL: `https://`, on the `verdaccio` service (set `VERDACCIO_URL` to it, no trailing slash)
- Private URL: `http://verdaccio.railway.internal:8080`
- Credentials: user `admin`, password in `VERDACCIO_ADMIN_PASSWORD` (on the `verdaccio` service)
- Auth: log in once with HTTP Basic on `PUT /-/user/org.couchdb.user:admin` (credentials repeated in the JSON body) to get a token, then send `Authorization: Bearer `, or put it in `.npmrc` as `///:_authToken=`; anonymous package requests get 401, new registrations get 409
- Health: `GET /` returns 200 with no credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| verdaccio | `ghcr.io/bon5co/verdaccio-railway:7.0.2@sha256:0330599243b13722f49ebfb55a4a206e8e31773c05bac09a36e6740c78892125` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `VERDACCIO_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/verdaccio/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/verdaccio-or-just-updated-private-npm-re)
