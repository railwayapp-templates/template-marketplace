# Deploy Kunsvelte-template on Railway

Kunsvelte-template is a starter for documentation sites, using SvelteKit 3.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kunsvelte-template)

## About

Kunsvelte-template is a starter for documentation sites, built with SvelteKit 3. Write pages in Markdown with mdsvex, and each folder becomes a section in the sidebar. It supports several languages, with one content folder for each, such as content/en and content/no. The design uses Tailwind CSS, Tailwind Typography, and daisyUI, with light and dark mode.

Kunsvelte-template builds to plain HTML, CSS, and JavaScript. Hosting it takes one small web server: no Node.js server, no database, and no environment variables to fill in.

Railway finds the Dockerfile in the repository and builds it in two stages. The first stage uses Bun to install the packages and build the site. The second copies the finished files into a Caddy image, which serves them. Railway provides the port, the public domain, and HTTPS. The domain is read during the build, so links for search engines point to your own address.

To write your own pages, eject the service to get your own copy of the repository. After that, every push deploys the site again.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kunsvelte-docs | [Haglund-software/Kunsvelte-docs](https://github.com/Haglund-software/Kunsvelte-docs) (root: /) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `VITE_PRIVACY_URL` | https://www.yoursite.com/en/privacy | Env to set option privacy link to hosted deployments. |
| `RAILPACK_SPA_OUTPUT_DIR` | build | Sets the build output |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** MDX, Svelte, TypeScript, CSS, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/kunsvelte-template)
