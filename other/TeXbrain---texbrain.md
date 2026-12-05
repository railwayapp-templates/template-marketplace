# Deploy TeXbrain on Railway

Browser LaTeX editor and Overleaf alternative with a private git proxy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/texbrain)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/texbrain?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=texbrain)

[TeXbrain](https://github.com/swimmingbrain/texbrain) is a free, open-source LaTeX editor that runs entirely in your browser, an Overleaf alternative with no account and no server-side compile. pdfTeX runs as WebAssembly in the tab, so the PDF preview updates as you type, and documents stay on your machine: in a folder on your disk (Chrome and Edge) or in the browser's own storage. It has multi-file projects, autocomplete, snippets, a problems panel that explains LaTeX errors, packages loaded on demand from TeX Live, a built-in git client for GitHub, GitLab, Codeberg and Bitbucket, and it keeps working offline. This template runs TeXbrain on Railway together with its own git proxy, so your git token and repositories never pass through a third-party relay.

Deploy, wait for the green check, and open the Railway domain. Click **Open Editor**: a welcome document compiles straight away. Start a project with **New Project**, **Open Folder** or **Clone Repository**.

**Why host it yourself: a private git proxy.** Browsers can't talk to git servers directly, so the hosted TeXbrain sends every clone, pull and push, with your access token in it, through the public relay at cors.isomorphic-git.org. This template runs that relay inside the same service, at `/git-proxy` on your own domain, and the editor uses it by default. Your token and your repository's contents go only from your browser to your server to your git host.

**The proxy is locked down,** so it can't be used as an open relay from Railway's network (which would make abuse reports land on you):
- only git clone, fetch, pull and push requests are relayed, nothing else;
- only to the hosts in `ALLOWED_GIT_HOSTS` (GitHub, GitLab, Codeberg and Bitbucket by default), never to IP addresses or Railway-internal names;
- only for requests from the editor's own page on your domain: browsers refuse to let another website use it;
- at most 120 requests a minute per visitor;
- behind the login, when you turn one on.

**Add your own git host** (a self-hosted GitLab, Gitea or Forgejo) by appending it to `ALLOWED_GIT_HOSTS`, for example `github.com,gitlab.com,codeberg.org,bitbucket.org,git.example.com`. Set it to `none` to turn the proxy off.

**Optional login:** set `EDITOR_PASSWORD` (and `EDITOR_USERNAME`, default `admin`) on the Variables tab to put the whole editor and its git proxy behind a browser sign-in. Without one the editor is open to anyone who has the URL. That is the same as the public site: nothing is stored on the server, every visitor's documents and tokens stay in their own browser, and the proxy refuses anything but git traffic to the allowed hosts. Turn the login on if you'd rather not share your server's bandwidth. The app manifest and icon stay public, so the browser can still offer to install TeXbrain as an app.

**Pushing to GitHub:** in the editor's Git panel, open Settings and paste a fine-grained personal access token with Contents: read and write for the repository. The token is stored in your browser only and is sent, per request, through your own proxy to GitHub.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| texbrain | [two-workspaces/texbrain](https://github.com/two-workspaces/texbrain) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port TeXbrain listens on. Do not change. |
| `EDITOR_PASSWORD` | (secret) | Set a password to put the editor and its git proxy behind a login. Leave empty for an open editor (documents never reach the server either way). |
| `EDITOR_USERNAME` | (secret) | Username for the optional login. Used only when EDITOR_PASSWORD is set; defaults to admin. |
| `ALLOWED_GIT_HOSTS` | github.com,gitlab.com,codeberg.org,bitbucket.org | Git hosts the built-in git proxy relays to, comma separated. Add your own GitLab or Gitea host here; set to none to turn the proxy off. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/texbrain)
