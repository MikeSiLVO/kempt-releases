<p align="center">
  <h1 align="center">Kempt</h1>
  <p align="center">
    Make your unkempt files kempt
    <br />
    <a href="https://github.com/MikeSiLVO/kempt-releases/releases"><strong>Download the beta</strong></a>
    ·
    <a href="docs/getting-started.md"><strong>Getting started</strong></a>
    <br /><br />
    If you find Kempt useful, <a href="https://ko-fi.com/mikesilvo">buy me a coffee</a> ☕
  </p>
</p>

---

Kempt renames and organizes TV shows and movies, re-encodes the ones that take too much room, and cleans up what's inside and beside them: titles, tracks, NFO files and artwork. It is a desktop app for Windows and Linux.

> **Kempt is in beta.** It renames, moves and re-encodes files, so try it on a copy or on something you have a backup of first. Every new name is shown before anything changes, most changes can be undone from History, and Shrink keeps the original until you approve the encode unless you turn that off. Linux is experimental.

## Guide

| Page | What is in it |
|---|---|
| [Getting started](docs/getting-started.md) | From a fresh install to your first rename |
| [Installing](docs/installing.md) | Downloads, Windows, Debian and Ubuntu, AppImage, where Kempt keeps its files |
| [Libraries and Home](docs/libraries.md) | Adding folders, scanning, matching titles, the Home screen |
| [Bringing new files in](docs/into-libraries.md) | From a download folder to the right place in your libraries |
| [Renaming your libraries](docs/renaming.md) | One title or a whole library, editions, split movies, what moves along |
| [Quick rename](docs/quick-rename.md) | Any folder of episodes, no library needed, saved lists |
| [Naming](docs/naming.md) | Presets, templates, every token, episode numbers |
| [Shrink](docs/shrink.md) | Smaller files with HEVC, quality, HDR, interlaced video |
| [Track removal](docs/tracks.md) | Taking out audio and subtitles you never use |
| [Metadata fixes](docs/metadata.md) | Junk titles, track names and wrong tags in MKV files |
| [NFO files, artwork and actors](docs/nfo-and-artwork.md) | What Kodi shows about your files, written and edited |
| [History and undo](docs/history.md) | What can be taken back and what can't, the activity log |
| [Settings](docs/settings.md) | Where each setting is |

## What it does

![Home](screenshots/home.png)

### Rename and organize

Pick a download folder and each show or movie goes to the folder it already has in your libraries, or to one you choose. Files you already have are renamed one title or a whole library at a time. Every new name is shown before anything changes, and subtitles, artwork and other files move along.

[Bringing new files in](docs/into-libraries.md) · [Renaming your libraries](docs/renaming.md) · [Quick rename](docs/quick-rename.md)

![Files on their way into the libraries](screenshots/rename.png)

### Name files your way

Start from a preset or build your own from a list of tokens, with example names as you type. Episodes can follow TMDB, TheTVDB's aired, DVD or absolute order, or one of the show's TMDB episode groups.

[Naming](docs/naming.md)

![Naming presets](screenshots/presets.png)

### Save space

Shrink finds video that HEVC would make smaller, estimates the saving and works through a queue. HDR10 and Dolby Vision are kept. HDR can be turned into SDR, and interlaced video can be deinterlaced. Every new file is checked before it is used.

[Shrink](docs/shrink.md)

![Shrink](screenshots/shrink.png)

### Remove audio and subtitles

Say which languages you want to keep, see what the others take, and remove them without encoding the video again.

[Track removal](docs/tracks.md)

![Track removal](screenshots/tracks.png)

### Fill in NFO files and artwork for Kodi

See what is missing or wrong for Kodi 21, 22 or 23, write it from TMDB, edit it by hand, and pick images from TMDB and fanart.tv.

[NFO files, artwork and actors](docs/nfo-and-artwork.md)

![NFO files and artwork](screenshots/artwork.png)

### Clean up MKV files

Remove junk titles and track names, correct wrong size tags and forced marks, and edit titles and tracks by hand.

[Metadata fixes](docs/metadata.md)

### Take it back

Renames, moves, title and track edits, NFO files and images can be undone. A video that Shrink or track removal replaced can't.

[History and undo](docs/history.md)

## Download

The files are under **Assets** in each [release](https://github.com/MikeSiLVO/kempt-releases/releases): an installer for Windows 10 and 11, and a `.deb` and an AppImage for Linux. [Installing](docs/installing.md) says which one you need and what to do when Windows warns about it.

## Problems and ideas

Open an [issue](https://github.com/MikeSiLVO/kempt-releases/issues) with your Kempt version, shown under **Settings, Advanced**, and what **History, Activity log** says. The log holds the names of your files, so take out what you don't want public.

## Credits

This product uses the TMDB API but is not endorsed or certified by TMDB.

Metadata provided by [TheTVDB](https://thetvdb.com). Please consider adding missing information or subscribing.

Artwork provided by [fanart.tv](https://fanart.tv).

Kempt runs [FFmpeg](https://ffmpeg.org/), [MKVToolNix](https://mkvtoolnix.download/) and [dovi_tool](https://github.com/quietvoid/dovi_tool). Their licenses and sources are in `THIRD_PARTY_LICENSES.txt`, installed with Kempt.

## License

Free for personal and other non-commercial use, not for redistribution. See [LICENSE](LICENSE).

Copyright (c) 2026 MikeSiLVO. All rights reserved.
