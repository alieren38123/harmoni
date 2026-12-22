# HARMONI (personal fork)

**English** · [Türkçe](readme.tr.md)

A Python app that downloads music from Spotify playlists and YouTube links with **yt-dlp**. It has a desktop interface and a command line.

> This repository is a fork of [Ssenseii/harmoni](https://github.com/Ssenseii/harmoni). The app is the work of Ssenseii and its contributors. For the current version and ready-made downloads, use the original project.

![Python](https://img.shields.io/badge/Python-3.9%2B-30363d?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows_%C2%B7_macOS_%C2%B7_Linux-30363d?style=flat-square)
[![License](https://img.shields.io/badge/license-MIT-30363d?style=flat-square)](LICENSE)

<img src="images/gui_main.png" alt="HARMONI home screen" width="100%">

## What is in this fork

| Branch | Contents |
|---|---|
| `main` | The original project at 1.2.0, as of 30 July 2026, plus this README |
| [`feature/download-controls`](../../tree/feature/download-controls) | My experiment with download controls for the desktop app |

The branch adds:

- 1 to 8 parallel downloads with a shared speed limit
- Live progress, speed and remaining time for each track
- Automatic retries with growing wait times
- Skipping tracks that are already in the folder
- A report of failed downloads after each run

**Status:** experimental. The change was proposed to the original project, the review asked for fixes, and it was closed in November 2026 without being merged. Known problem: cancelling a download can freeze the app.

## What the app does

- Imports Spotify playlists from an [Exportify](https://exportify.net) CSV file, with no API setup
- Optionally connects to your Spotify account for playlists and liked songs
- Downloads from YouTube links or by searching for artist and song
- Writes track information into MP3 files
- Finds duplicates and tidies the library

<table>
  <tr>
    <td width="50%"><img src="images/gui_downloads.png" alt="Downloads screen"></td>
    <td width="50%"><img src="images/gui_youtube.png" alt="YouTube search screen"></td>
  </tr>
  <tr>
    <td align="center">Downloads</td>
    <td align="center">YouTube search</td>
  </tr>
</table>

## Run from source

Requires Python 3.9 or newer and ffmpeg.

```bash
git clone https://github.com/alieren38123/harmoni.git
cd harmoni
pip install -r requirements.txt
python gui_main.py
```

Use `python main.py` for the command line version. To try the download controls, switch to the branch first:

```bash
git switch feature/download-controls
```

## Documentation

Guides from the original project: [installation](docs/guides/installation.md) · [desktop app](docs/guides/gui.md) · [command line](docs/guides/cli.md) · [Spotify setup](docs/guides/spotify-setup.md) · [settings](docs/guides/configuration.md) · [Docker](docs/guides/docker.md)

## License and use

[MIT](LICENSE), Copyright (c) 2025 Ssenseii.

For personal use only. Respect copyright and the terms of the services you use.
