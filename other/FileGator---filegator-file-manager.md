# Deploy FileGator on Railway

Multi-user file manager with private uploads, shared folders and links

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/filegator-file-manager)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/filegator-file-manager?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=filegator-file-manager)

[FileGator](https://github.com/filegator/filegator) is a multi-user file manager for uploading, organizing and sharing files from a web browser. Give each account a home folder and choose who can read, write or download its contents.

Open the FileGator domain. Sign in as `admin` with `ADMIN_PASSWORD` from the service variables. The wrapper replaces the upstream sample password before serving the first request. Set your own password in FileGator and store it safely. Changing the variable does not reset an existing account.

Create a separate account for each collaborator. Leave the guest account without permissions for private storage. Anyone with a public share link may be able to read its contents.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| FileGator | [two-workspaces/filegator](https://github.com/two-workspaces/filegator) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | FileGator HTTP port. Leave at 8080. |
| `ADMIN_PASSWORD` | (secret) | Generated first password for admin. Change it in the app after signing in. Only used on an empty volume. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/filegator-file-manager)
