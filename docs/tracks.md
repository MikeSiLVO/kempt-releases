# Track removal

[Back to the overview](../README.md)

**Shrink, Tracks** takes audio and subtitles you never use out of your files. The video isn't encoded again, so there is no loss of quality.

![Track removal](../screenshots/tracks.png)

It works on MKV and MP4 files. On Linux, MKV files need MKVToolNix.

## Say what stays

Press **Change…** at the top to pick which tracks stay. [Audio and subtitles](shrink.md#audio-and-subtitles) lists the choices, which Shrink uses too.

## Look before you remove

1. Search for a title and press **Check**, or press **Check everything** for all libraries.
2. Each card says which tracks would go and about how much they take.
3. **Tracks** opens the full list. What is ticked goes. Change it by hand as you like.
4. **Queue** puts the files in the [Shrink queue](shrink.md#the-queue).

A file always keeps at least one audio track.

**also worth shrinking** on a card means an encode would make its files smaller too. An encode leaves out the same tracks.

## The new file

It is checked before it is used: the same video, the same length and every track that stays. Then it replaces the original or waits for your review, by the same [setting](shrink.md#what-happens-to-the-original) as an encode. A replaced original can't be brought back.
