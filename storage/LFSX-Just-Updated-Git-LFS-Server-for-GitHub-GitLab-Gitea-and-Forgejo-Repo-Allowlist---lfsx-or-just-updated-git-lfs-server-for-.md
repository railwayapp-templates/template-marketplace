# Deploy LFSX | (Just Updated) Git LFS Server for GitHub, GitLab, Gitea and Forgejo, Repo Allowlist on Railway

LFSX Git LFS server for GitHub, GitLab, Gitea and Forgejo, with allowlist

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lfsx-or-just-updated-git-lfs-server-for-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill and a fresh deploy is locked down: it serves no repository at all until you set which ones. LFSX is an open-source, self-hosted Git LFS server for GitHub, GitLab, Gitea and Forgejo. Your Git clients keep pushing large files with their normal forge token, and the objects land on a Railway volume you own.

This template runs one service, **lfsx**: a single Rust binary with no database, storing LFS objects on a volume mounted at `/var/lib/lfsx`. LFSX has no user accounts. A client sends the token it already uses to clone, and the server asks the forge what that token may do on the repository, so the forge stays the only place permissions are managed.

**Locked by default.** Upstream serves every repository on the forge unless `LFSX_ALLOWED` is set, which on github.com means anyone with an account could store files on your disk. This template generates `LFSX_ALLOWED` as a random owner that no account has, so every repository answers `404` until you replace it with your own list, such as `acme/*` or `acme/assets,partner/media`. The metrics page is moved to private port 9090, so `/metrics` answers `404` on the public domain.

**Using it.** Set `LFSX_ALLOWED` to your repositories, then in a clone run `git config lfs.url https://YOUR_DOMAIN/acme/assets` (or set it in `.lfsconfig`) and push as usual. GitHub is the default forge. For GitLab, Gitea or Forgejo add `LFSX_AUTH` (`gitlab`, `gitea`) and the forge API address (`LFSX_GITLAB_API_URL` or `LFSX_GITEA_API_URL`) to the service.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `lfsx` service; also in the variable `LFSX_PUBLIC_URL`)
- Private URL: `http://lfsx.railway.internal:8080`
- Credentials: a personal access token from your own forge (not template variables)
- Auth: the template variable `LFSX_ALLOWED` decides which repositories are served; send the forge token as the Basic auth password (any username) or as a Bearer token on `/{org}/{repo}/...`; a request without a token or with a wrong token answers `401`, and a repository outside `LFSX_ALLOWED` answers `404`
- Health: `GET /health` returns 200 (`GET /ready` too)

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| lfsx | `ghcr.io/bon5co/lfsx-railway:1.26.54@sha256:a3bdfba29eed15d045cacb3d383a891a5a0ac5e6b83bfbaf672901a85f28ab47` | Web service |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/lfsx`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/lfsx-or-just-updated-git-lfs-server-for-)
