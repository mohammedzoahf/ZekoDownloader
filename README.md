# ZekoDownloader

A minimal, fast Windows desktop utility for downloading YouTube videos, Shorts, playlists, and channels in MP4 (H.264 + AAC) with embedded creator subtitles.

## Features
- **Paste & Go Queue:** Paste one or multiple YouTube links (one per line) to queue and download automatically.
- **Playlists & Channels:** Automatically creates a subfolder, numbers videos (`1 - ...`, `01 - ...`), and downloads channels from **oldest to newest**.
- **Resume Support:** Stop anytime and resume incomplete downloads without re-downloading finished videos.
- **Embedded Subtitles:** Downloads creator-uploaded subtitles and embeds them inside the `.mp4` file.
- **Auto-Updates `yt-dlp`:** Silently keeps `yt-dlp.exe` up to date in the background.
- **Windows Theme Sync:** Automatically follows Windows Light/Dark mode and supports Arabic RTL titles.

## Installation
Download **`ZekoDownloader-Setup.exe`** from the [Releases](https://github.com/mohammedzoahf/ZekoDownloader/releases) page and run it.
*(Automatically installs `.NET 8 Desktop Runtime`, `yt-dlp.exe`, and `ffmpeg.exe` if missing.)*
