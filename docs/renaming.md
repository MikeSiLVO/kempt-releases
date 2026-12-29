# Renaming your libraries

[Back to the overview](../README.md)

Files in a library are renamed from the **Shows** and **Movies** pages. The names follow the library's own [naming](naming.md).

- **One title**: press **Open** on its card, look over the new names, and press **Apply**.
- **A whole library**: pick the library at the top, then press **Rename**. Kempt reads the matched titles and shows all their new names in one table. Titles whose match may be wrong are left out.

Files that already have the right name are not touched, and a title that is named right is marked kempt.

## The rename table

The same table is used here and in the Inbox. Tick what you want renamed. A colored line shows the state of each row.

| Row | What it means |
|---|---|
| Ready | Will be renamed when it is ticked. |
| Same name | Already right. |
| Collision | Another file has that name or would get it. Nothing is ever overwritten. |
| Needs review | Kempt isn't sure which episode it is. It starts unticked. |
| No match | No show, movie or episode was found for it. |

The buttons above the table switch between three layouts:

- **New name under the old one**
- **Side by side**, with a divider you can drag
- **Folder trees**, the folders as they are and as they will be. Click a file on one side to find it on the other.

**Columns** adds video, audio and length to the episode and size.

Click the heading of a show or movie to fold it. Right-click it to change the match, the [episode numbering](naming.md#episode-numbers) or whether the year stays in names.

## Movies

- **Editions** such as Extended or Director's Cut are read from the file's name after the year. Click the edition in the table to change it. Plex reads at most 32 characters of one.
- **Movies split over several files** keep their parts in order. Endings such as `cd1`, `part 1` and `disc1` are recognized.
- **Trailers, samples and other extras** keep their names, and so do videos in subfolders of a movie's folder.

## What moves along

Files that belong to a renamed video go with it: subtitles, artwork, NFO files and anything else named after it. When all videos of a folder move, the rest of the folder follows. The table lists them under **Also moves**.

## Emptied folders

When a move leaves a folder empty, Kempt asks whether to delete it. A folder that holds only junk files counts as empty and goes to the recycle bin or trash. The folder you scanned starts unticked.

Under **Settings, Organize** you can:

- always delete or always keep emptied folders. The default is to ask.
- change what counts as junk. The default is `Thumbs.db`, `.DS_Store`, `*.nfo`, `*.txt`, `*.sfv`, `*.md5`, `*.url` and `sample*`. An NFO file that describes a show or movie is not junk.
- protect folders that must stay. Library folders and Inbox folders always do.

## Undo

Every rename can be undone from [History](history.md), along with the files that moved with it.
