# Deploy CryptPad | Encrypted Docs, Sheets & Slides, Google Docs Alternative on Railway

End-to-end encrypted office suite. Docs, sheets and slides, ready to edit

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cryptpad-office)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/cryptpad-office?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=cryptpad-office)

[CryptPad](https://cryptpad.org/) is an end-to-end encrypted office suite: documents, spreadsheets, presentations, rich text, kanban, forms and whiteboards, edited together in real time. Everything is encrypted in the browser, so the server stores only data it can't read. This template wires up the two domains CryptPad requires and includes the office editors.

Two services and one volume. **CryptPad** holds the app and all data. **Sandbox** is a small proxy that gives CryptPad its second domain.

- **The sandbox domain is already set up.** CryptPad runs its editors on a separate domain, so a malicious document can't reach your account's keys. It refuses to work without one, which is the usual reason a CryptPad deploy fails. Both addresses are configured for you.
- **Docs, Sheets and Slides included.** The office editors are normally a separate download of about 600 MB. Here they are built into the image, so they work on first open and a redeploy doesn't fetch them again.
- **Nobody can claim your instance.** The first admin needs a generated token, so opening the URL first gets a stranger nothing.
- **Sized for small plans.** One server node per level instead of upstream's two, about 270 MB at idle.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| CryptPad | [two-workspaces/cryptpad-office](https://github.com/two-workspaces/cryptpad-office) (root: /) | Web service |
| Sandbox | `caddy:2.11.9-alpine` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | CryptPad | 3000 | Port the service listens on - leave as is |
| `CRYPTPAD_ORIGIN` | CryptPad | - | Main address. Change it when you add a custom domain |
| `CRYPTPAD_INSTALL_TOKEN` | CryptPad | (secret) | One-time token that makes you the first admin |
| `CRYPTPAD_SANDBOX_ORIGIN` | CryptPad | - | Sandbox address, which isolates documents from your account. Must differ from the main address |
| `CRYPTPAD_ADMIN_SETUP_URL` | CryptPad | - | Open this once to create the first admin account |
| `PORT` | Sandbox | 8080 | Port the service listens on - leave as is |
| `CRYPTPAD_UPSTREAM` | Sandbox | - | CryptPad on the private network - leave as is |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "exec caddy reverse-proxy --from :$PORT --to http://$CRYPTPAD_UPSTREAM"`

**Category:** Other · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/cryptpad-office)
