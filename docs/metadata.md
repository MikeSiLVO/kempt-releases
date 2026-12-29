# Metadata fixes

[Back to the overview](../README.md)

MKV files hold a title, track names and size numbers of their own, and players show them. These tools clean them up in place. Video, audio and subtitles stay as they are.

They work on MKV files only. On Linux they need MKVToolNix.

## Fix names

**Shrink, Fix names** finds:

- release names, web addresses and credits in the title or in a track's name
- titles that have nothing to do with the file, or only a number from a disc
- subtitles named forced that aren't marked so, and forced marks on audio or video
- commentaries that play by default

Release names, credits and web addresses are ticked for you. What may be fine is yours to tick. Press **Keep** to leave something as it is for good.

Titles and names that are always junk to you go on the **always junk** list, one a line. A `*` at the start or end stands for anything, as in `* - GRP`.

## Fix tags

**Shrink, Fix tags** finds size and bitrate numbers that don't fit the file. This happens when an encode kept the numbers of its source. **Fix** counts them again, which reads the whole file.

**Details** shows what the tags say beside what each track really takes.

## Edit tracks

**Edit tracks…** on a card in Shows or Movies changes a file's title, and the name, language, default and forced marks of each track. **Save to matching files…** makes the same track changes in every file of the title that has the same tracks, such as the rest of a season.

## Undo

Changes to titles and tracks can be undone from [History](history.md). Fixed size numbers can't.
