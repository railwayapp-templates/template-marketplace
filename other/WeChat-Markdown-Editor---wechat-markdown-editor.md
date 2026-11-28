# Deploy WeChat Markdown Editor on Railway

Markdown editor that renders styled WeChat articles, with live preview

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wechat-markdown-editor)

## About

[doocs/md](https://github.com/doocs/md) is a browser-based Markdown editor that renders your text instantly into styled articles for WeChat Official Accounts, with themes, code highlighting and one-click copy.

This template runs the official `doocs/md:latest` image, a static web app served by nginx on port 80. There is no database and no login: open the generated URL and start writing. Your documents are kept in the browser's local storage.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| WeChat Markdown Editor | `doocs/md:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/wechat-markdown-editor)
