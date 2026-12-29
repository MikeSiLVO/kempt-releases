# NFO files, artwork and actors

[Back to the overview](../README.md)

NFO files hold what Kodi shows about a movie, show or episode: title, plot, cast, ratings and more. Kempt writes them the way Kodi's own export does, from TMDB, and gets the artwork that goes with them.

![NFO files and artwork](../screenshots/artwork.png)

Press **NFO and artwork** on the Shows or Movies page for everything in the list, or **NFO files…** on one title. Kempt first shows what is there, missing or wrong. Nothing is written until you press **Write**.

## NFO files

| State | What it means |
|---|---|
| missing | Not there. Ticked for you. |
| something wrong | It can't be read, is for another title or episode, has no title or id, doesn't fit the video, or says "never watched", which Kodi takes over. Tick it to have it written again. |
| fine | Nothing to do. Tick it to bring it up to date with TMDB. |

- Click a file to see the text that would be written.
- When an NFO is replaced, your own rating, the sort title and what Kodi put in, such as how often it was watched, stay.
- An episode whose number changes with its new name gets its NFO after you rename it.

### Kodi versions

**For** sets the Kodi the files are meant for: 21 Omega, 22 Piers, 23 Q or any. **Any Kodi** is the default and works with all three. It matters most for a video with several episodes. Kodi 21 reads one NFO for all of them, later versions read one for each.

### Editing

**Edit…** opens what an NFO says: titles, dates, plot, rating, genres, cast and more. Anything else in the file stays as it was.

![Editing an NFO file](../screenshots/editor.png)

## Artwork

Tick the kinds you want.

| | Kinds |
|---|---|
| On by default | Poster, fanart, clearlogo, landscape |
| Off by default | Keyart, banner, clearart, episode thumbs, discart (movies), characterart (shows) |

Seasons get their own poster, landscape and banner when those kinds are on.

**Write** fills each empty place that is ticked with the most popular image in your language. Images that are already there are kept.

Click an image to pick another. The picker has everything TMDB and [fanart.tv](https://fanart.tv) offer, by popularity or size, in any language. **From a file…** takes one of your own.

![Picking a poster](../screenshots/picker.png)

Movie artwork can be named after the video, as `Film-poster.jpg`, or by its kind, as `poster.jpg`. Kodi reads both. The first is the default.

A personal fanart.tv key is optional. With one under **Settings, General**, new images show up after 2 days instead of 7.

## Actors

Kempt can save photos of the actors in an `.actors` folder, where Kodi looks for them. This is off by default. Choose the cast alone or the cast and guests.

## Undo

Written, edited and replaced files can be undone from [History](history.md). A file that was changed since stays as it is.
