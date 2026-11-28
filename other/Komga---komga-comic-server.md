# Deploy Komga on Railway

Organize and read your comics, manga and eBooks from any device.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/komga-comic-server)

## About

![Komga logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/komga.svg)

Komga is an open source **media server for comics, manga, BDs, magazines and eBooks**. Point it at folders of CBZ, CBR, PDF and EPUB files and it builds a browsable library with series, covers, metadata, collections and reading lists. Read in the built-in web reader, sync progress with Kobo e-readers and KOReader, or use OPDS apps such as Panels, Chunky and Moon+ Reader. It is MIT licensed with about 6,800 GitHub stars, and 1.30.1 shipped in November 2026. This template runs Komga on Railway with a persistent volume for its database and your books, a 512 MB Java heap, and a public HTTPS domain. Komga is free software with no paid tier, and hosting it on Railway costs about $5/month plus volume storage for your files.

---

Comic and manga collections grow quickly, and reading them across a tablet, phone and e-reader means copying files around. Komga keeps one library on a server and serves it to every device, remembering where you stopped. Hosting it on Railway means the library is reachable from anywhere over HTTPS, not only on your home network, and nothing depends on a computer staying switched on at home.

**Search and filters.** Full-text search covers series, books, authors, tags and publishers, and filters let you browse by status, genre, language, age rating or read progress.

**Libraries and series.** Each library is a folder. Komga groups files into series by subfolder, reads embedded metadata such as ComicInfo.xml and EPUB data, and lets you edit titles, summaries, authors, tags and age ratings.

**Web reader.** Read in the browser with paged, continuous vertical (webtoon) and double-page modes, left-to-right or right-to-left for manga.

**eBooks too.** EPUB files open in a dedicated reader, alongside PDFs and image-based comics.

**Collections and read lists.** Group series across libraries into collections, and build ordered reading lists for crossovers and events.

**Personal touches.** Mark books read or unread, keep per-series reading direction, see what's on deck next in each series, and pick up the next unread issue from the home page.

**Reading progress everywhere.** Progress is tracked per user and syncs to Kobo devices through Kobo Sync and to KOReader through its sync plugin.

**OPDS and API.** OPDS v1 and v2 feeds work with many reading apps, and a REST API powers third-party clients, including the Komga extension for Mihon, formerly Tachiyomi.

**Users and restrictions.** Create accounts for family or friends, limit them to certain libraries, and restrict content by age rating or labels.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Komga | `gotson/komga:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Container timezone |
| `PORT` | 25600 | Railway routing signal |
| `SERVER_PORT` | 25600 | HTTP server listening port |
| `JAVA_TOOL_OPTIONS` | -Xmx512m | JVM max heap size |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/komga-comic-server)
