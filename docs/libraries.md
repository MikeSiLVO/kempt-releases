# Libraries and Home

[Back to the overview](../README.md)

A library is a folder that holds your shows or your movies. Kempt lists what is in it and finds out what each title is. That is what renaming, Shrink, track removal, metadata fixes and NFO files work on.

![Home](../screenshots/home.png)

## Adding and scanning

Libraries are managed under **Settings, Libraries**. Add as many as you like, on any drive. Each one holds either shows or movies.

| Button | What it does |
|---|---|
| Scan | Looks for new, moved and deleted files. Nothing on disk changes. |
| Enabled | A library that is off isn't offered for new files, and **Scan all** under Libraries on Home skips it. Its titles stay listed. |
| Edit | The library's name, what it holds and [how its files are named](naming.md). |
| Shrink | [Quality, audio and subtitles](shrink.md) for this library alone. |
| Remove | Takes the library out of Kempt. Nothing on disk is touched. |

Kempt expects a folder for each show. A movie can have a folder of its own or lie loose in the library.

Work that reads more than one drive asks first and names the drives.

### What a library holds

With **For** in the settings of a shows library you can say which resolutions it takes, such as "4K and up" or "1080p and below". New files are then offered the library that takes them. The default is any resolution.

## Matching

**Match** on the Shows or Movies page looks up every title that isn't matched yet. When a folder has an NFO file with an id in it, that id decides.

| State | What it means |
|---|---|
| pending | Not looked up yet. |
| matched | Found. |
| ambiguous | More than one title fits. Pick the right one. |
| unmatched | Nothing found. Pick one by hand. |
| wrong match? | The folder goes by another title or year than the match. Pick another, or press **Keep match**. |
| kempt | Named the way you want. It leaves the list of things to do. |
| excluded | Left out by you. |

**Pick…** opens a search with posters. You can search for any title there.

A title becomes kempt when its files are named right after a rename. **Mark kempt** does the same by hand, for a title you want left as it is.

## Finding things

Both pages have a filter, a chip for each state, sorting by name, size or date added, and letters to jump by.

## Missing titles

A title whose files are gone is shown as missing after a scan. It stays until you press **Remove from index**, so a drive that wasn't plugged in loses nothing.

## Home

- **Needs you** lists what waits for a decision. Each line opens the screen that settles it.
- **Inbox** holds your download folders, with **Scan** for one and **Scan all**.
- **Shrink** shows what re-encoding can win back and what is queued.
- **Last changes** lists the newest renames, edits and written files.
- **Libraries** shows how each one stands and the room left on its drive.
