# Naming

[Back to the overview](../README.md)

Files and folders are named by a template: plain text with tokens in curly brackets that Kempt fills in for each file. `{show} - {s00e00} - {title}` gives `Breaking Bad - S01E01 - Pilot`.

Naming can be set in three places:

- **Each library** has its own, under **Settings, Libraries, Edit**.
- **Settings, General** holds one naming for shows and one for movies. New libraries start with it, and [Quick rename](quick-rename.md) uses the one for shows.
- **An open session** in Quick rename has its own until you close it.

## Presets

![Naming presets](../screenshots/presets.png)

| Preset | Example |
|---|---|
| Clean (default) | `Breaking Bad (2008) - S01E01 - Pilot 1080p.mkv` |
| Quality and audio | `Breaking Bad (2008) - S01E01 - Pilot WEBDL-1080p EAC3.mkv` |
| TRaSH Guides | The naming from the TRaSH Guides, with quality, audio, HDR, codec and release group |
| With TMDB ID | Like Clean, with `{tmdb-1396}` in the folder name, and for movies in the file name too |

Movies have the same four.

- **Save as preset…** keeps your own naming under a name you choose.
- **Manage…** shows every preset with example names. You can rename and delete your own, and take Kempt's off the menu and put them back.

## Templates

- A folder template can have several levels, split by `/`: `{show} ({year})/{season_dir}`.
- A token without a value is left out, and so are the brackets or dashes around it.
- The file extension is added for you.
- **Tokens** beside a template lists every token with an example. Click one to insert it.

### Tokens for shows

| Token | Example | |
|---|---|---|
| `{show}` | Breaking Bad | Name of the show |
| `{title}` | Pilot | Title of the episode |
| `{s00e00}` | S01E03 | Season and episode, `S01E03E04` for a file with two |
| `{season}` `{episode}` | 1, 3 | Numbers as they are |
| `{ss}` `{ee}` | 01, 03 | Numbers with two digits |
| `{ee_extras}` | E04E05 | The other episodes in the same file |
| `{ee_last}` | 05 | The last episode in the same file |
| `{absolute}` | 105 | The episode's count through the whole show, `105-106` for two |
| `{year}` `{yy}` `{year_paren}` | 2008, 08, (2008) | Year the show started |
| `{year_if_ambig}` | (2008) | The year, only for a show that shares its name with another |
| `{season_dir}` | Season 01 | Season folder, for folder names only |
| `{tmdb_tag}` `{tvdb_tag}` `{imdb_tag}` | {tmdb-1396} | Ids that Kodi, Plex, Jellyfin and Emby read |

### Tokens for movies

| Token | Example | |
|---|---|---|
| `{movie}` | Lethal Weapon | Title of the movie |
| `{original_title}` | Le Fabuleux Destin d'Amélie Poulain | Title in the language it was made in |
| `{year}` `{yy}` `{year_paren}` | 1987, 87, (1987) | Year it came out |
| `{edition}` | Extended | Edition, empty when the file names none |
| `{edition_tag}` | {edition-Extended} | Edition as Plex and Kodi 22 read it |
| `{part}` | part1 | Part of a movie split over several files |
| `{tmdb_tag}` `{imdb_tag}` | {tmdb-941} | Ids that Kodi, Plex, Jellyfin and Emby read |

### Tokens for both

| Token | Example | |
|---|---|---|
| `{quality}` | WEBDL-1080p | Source and resolution |
| `{source}` | WEBDL | Where the release came from |
| `{resolution}` | 1080p | |
| `{dynamic_range}` | HDR | Empty for SDR |
| `{hdr}` | HDR10 | DV, HDR10 or HLG, empty for SDR |
| `{audio}` | TrueHD Atmos | Audio codec, with its DTS kind or Atmos |
| `{acodec}` `{atmos}` `{aprofile}` | EAC3, Atmos, JOC | The parts of that |
| `{channels}` | 5.1 | |
| `{alang}` `{slang}` | eng | Language of the audio and of the subtitles |
| `{subs}` | yes | Whether it has subtitles |
| `{vcodec}` `{vprofile}` `{bitdepth}` | h264, High, 10 | |
| `{width}` `{height}` `{aspect}` `{framerate}` | 1920, 1080, 16:9, 23.976 | |
| `{vbitrate}` `{abitrate}` `{samplerate}` | 5000, 640, 48 | Bitrates in kb/s, sample rate in kHz |
| `{release_group}` `{proper}` | NTb, PROPER | |
| `{duration}` `{duration_min}` | 42:35, 42 | |
| `{container}` `{ext}` | mkv | |

## Episode numbers

Not every source numbers a show the same way. **Settings, General, Episode numbering** sets which numbers your files get:

- TMDB aired order (default)
- TheTVDB aired order
- TheTVDB DVD order
- TheTVDB absolute order, for anime

A show without the chosen order keeps TMDB's numbers.

One show can have its own. Right-click its heading in the rename table and choose **Episode numbering…**. The list there also holds the show's TMDB episode groups, such as a story order.

With **Cross-check episode order against TheTVDB** on, which is the default, an episode that the two sources number differently is marked for review and starts unticked. The TheTVDB orders above need this setting on.

## Episode titles

When TMDB and TheTVDB have different titles for an episode, **Settings, General, Episode titles** decides which one is used. TheTVDB is the default. A stand-in such as "Episode 4" or "TBA" is never used when the other has a real title.

## Spelling and characters

- **Settings, Normalize** rewrites how sources, codecs and resolutions are spelled, such as `web-dl` to `WEBDL`.
- **Settings, Characters** swaps characters in names. By default `:` becomes ` -`, `/`, `\` and `|` become `-`, `<` and `>` become round brackets, `"` becomes `'`, and `?` and `*` are dropped. Characters no system allows are always removed.
- **Settings, General, Language** sets the language of titles, `en-US` by default.
