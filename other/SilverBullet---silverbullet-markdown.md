# Deploy SilverBullet on Railway

Write, link and query Markdown notes in your own private wiki.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/silverbullet-markdown)

## About

![SilverBullet logo](https://github.com/silverbulletmd.png)

SilverBullet is an open source **Markdown note-taking app and personal knowledge base** that runs in the browser. Every page is a plain `.md` file in a folder you own, and SilverBullet adds live preview editing, wiki links with backlinks, tasks, templates and an object index you can query like a database. Space Lua, its built-in scripting language, lets you build your own commands, widgets and dashboards right inside your notes. Recent releases added multi-space hosting with user accounts, single sign-on and revision history. SilverBullet is MIT licensed with about 6,600 GitHub stars, and 2.12.1 shipped in October 2026; this template follows the latest image. It deploys SilverBullet on Railway with a persistent volume for your notes. Notion Plus costs about $10–12 per user per month (approximate), and Obsidian Sync is a paid add-on. SilverBullet on Railway usually costs about $5/month for a private notes server you can open from any device.

---

Most note apps keep your writing in a proprietary format on someone else's servers. SilverBullet keeps every page as Markdown on your own volume, so your notes stay readable by any editor, easy to back up and free of lock-in.

**Live preview Markdown.** Write in Markdown and see formatting, links, tables and images rendered as you type, with an optional Vim mode.

**Links and backlinks.** Connect pages with wiki links, see linked mentions on every page, and create pages simply by linking to them.

**Objects and queries.** Pages, tasks, tags and frontmatter become indexed objects. Query them to build live lists, such as open tasks, recent meetings or project pages.

**Space Lua.** Write small Lua scripts inside your notes to add commands, slash commands, widgets and custom views.

**Templates and journals.** Use page templates for meeting notes, daily journals and project pages.

**Works offline.** Install it as a progressive web app; it keeps a local copy in the browser and syncs changes when you reconnect.

**Accounts and spaces.** Host several spaces on one server, each with its own address and access rules, and invite people with read or write roles.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| silverbullet | `ghcr.io/silverbulletmd/silverbullet` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | HTTP port served and health-checked |
| `SB_FOLDER` | /data/space | Server root, one level below the volume |
| `SB_SPACE_NAME` | My Space | Name of the first space, bound at / |
| `SB_ADMIN_PASSWORD` | (secret) | First administrator account password |
| `SB_ADMIN_USERNAME` | (secret) | First administrator account username |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/silverbullet-markdown)
