# Deploy Verdaccio on Railway

Private npm registry and caching proxy; only your accounts read or publish

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/verdaccio-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/verdaccio-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=verdaccio-server)

[Verdaccio](https://github.com/verdaccio/verdaccio) is an open-source npm registry you run yourself: publish private packages to it with the npm, pnpm or Yarn you already use, and it fetches everything else from npmjs and keeps a copy. This template runs the official image of the current stable line, 7.x, with one volume, and creates your account on the first boot.

- **Closed to strangers.** Out of the box, Verdaccio lets anyone who finds the address read every package, create an account and publish. Here an account is needed to read as well as to publish, nobody can register, and the first account gets a generated password. Each of these is a variable.
- **Tokens survive a redeploy.** Packages, accounts and the secret behind every npm token are on the volume, and the secret has a second copy there.
- **The npmjs cache can't fill the volume.** At 85% full, the packages from npmjs that were unused the longest are removed. Your own packages are never touched.
- **Sized for small plans.** Large npmjs packages are handled one or a few at a time, depending on the memory of the service, so big installs take longer instead of running out of memory. 1 GB is comfortable; see Memory below for 0.5 GB.
- **A clear page instead of a crash loop.** If a variable is wrong, the domain says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Verdaccio | `ghcr.io/two-workspaces/verdaccio-server:8edf0a8` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 4873 | Port Verdaccio listens on; the Railway domain points here. Leave it at 4873. |
| `ADMIN_USER` | (secret) | Name of the first account: letters, digits, dots, dashes, underscores. |
| `PUBLISHERS` | - | Optional: the accounts that may publish and unpublish, separated by commas. Empty: every account may. |
| `EXTRA_USERS` | - | Optional: more accounts as name:password, separated by commas, for example ci:LONG-PASSWORD,alice:LONG-PASSWORD. Removing one here deletes the account. |
| `EXTRA_CONFIG` | - | Optional: YAML in the form of Verdaccio's config.yaml, combined with this template's settings. |
| `MAX_BODY_SIZE` | - | Optional: largest publish, for example 200mb. The tarball counts a third more than its size. Empty: a tenth of the service's memory, 20 to 100 MB. |
| `ADMIN_PASSWORD` | (secret) | Password of the first account (12 to 72 characters). Generated; read it here to sign in. A new value replaces the password and ends its tokens. |
| `ANONYMOUS_READ` | false | false: installing needs an account. true: anyone with the address can read all packages, private ones too, and use this server as their npm mirror at your cost. |
| `PRIVATE_SCOPES` | - | Optional, recommended: your own npm scopes, for example @acme. They are never looked up on npmjs, so nobody can slip in a package of the same name there. |
| `ALLOW_REGISTRATION` | false | true lets anyone create an account with npm adduser. New accounts can read everything, and publish unless PUBLISHERS is set. |
| `VERDACCIO_PUBLIC_URL` | - | Optional: a fixed address for tarball links, with https://. Empty: links follow the domain a request came in on, custom domains included. |

## Configuration

- **Healthcheck:** `/-/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/verdaccio/storage`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/verdaccio-server)
