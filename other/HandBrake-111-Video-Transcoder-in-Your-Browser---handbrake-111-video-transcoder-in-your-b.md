# Deploy HandBrake 1.11 Video Transcoder in Your Browser on Railway

HandBrake GUI in a browser tab with login, watch folder and file manager.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/handbrake-111-video-transcoder-in-your-b)

## About

HandBrake is the open-source video transcoder for converting video from almost any format to MP4 or MKV with modern codecs (H.264, H.265, AV1, VP9). This template runs the full HandBrake 1.11 desktop app in your browser, behind a login page, with a persistent volume, a watch folder and a web file manager for uploads and downloads.

> Community template, not affiliated with the HandBrake project or the image maintainer.

HandBrake is a desktop application. The image used here (jlesage/handbrake) runs it in a virtual X display and streams it to the browser with noVNC, so you get the real HandBrake GUI with all presets, filters, subtitles and queue features, without installing anything locally.

On Railway the GUI is protected by the image's built-in login page; the password is generated at deploy. Everything is stored on one volume: HandBrake's settings, custom presets and queue, plus folders for sources, automatic conversion and results. Upload sources and download results through the web file manager, or drop files into the watch folder and HandBrake converts them on its own with the preset you choose.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| HandBrake | [baranberkay96/handbrake-railway](https://github.com/baranberkay96/handbrake-railway) (branch: main) (root: /services/handbrake) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Etc/UTC | Time zone, e.g. Europe/Berlin. |
| `PORT` | 5800 | Web GUI port (public domain target and healthcheck). |
| `DARK_MODE` | 1 | 1 = dark theme, 0 = light. |
| `DISPLAY_WIDTH` | 1920 | Width of the virtual screen in pixels. |
| `DISPLAY_HEIGHT` | 1080 | Height of the virtual screen in pixels. |
| `AUTOMATED_CONVERSION` | 1 | 1 = convert every video dropped into /config/watch automatically, 0 = off. |
| `AUTOMATED_CONVERSION_FORMAT` | mp4 | Container of automatically converted files (mp4 or mkv). |
| `AUTOMATED_CONVERSION_PRESET` | General/Very Fast 1080p30 | HandBrake preset for automatic conversion, as Category/Preset Name. |
| `WEB_AUTHENTICATION_PASSWORD` | (secret) | Login password, generated at deploy. 12-256 characters without spaces; anything else locks the login until fixed. |
| `WEB_AUTHENTICATION_USERNAME` | (secret) | Login user name for the web GUI (letters, digits, . _ @ -). |
| `AUTOMATED_CONVERSION_KEEP_SOURCE` | 1 | 1 = keep the source in /config/watch after conversion, 0 = delete it. |
| `HANDBRAKE_GUI_QUEUE_STARTUP_ACTION` | NONE | What the GUI does with a saved queue at start: PROCESS, CLEAR or NONE. |

## Configuration

- **Healthcheck:** `/site.webmanifest`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other · **Tags:** handbrake, video, transcoding, encoder, h265 · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/handbrake-111-video-transcoder-in-your-b)
