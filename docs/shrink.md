# Shrink

[Back to the overview](../README.md)

Shrink re-encodes video to HEVC (x265), so it takes less room. It works on the titles in your [libraries](libraries.md).

![Shrink](../screenshots/shrink.png)

Encoding always costs some quality. Graphics cards aren't used for it.

## Finding what is worth it

Nothing is read until you ask. **Check** on a title reads its media details, the check button above the list those of every title in it.

| Verdict | What it means |
|---|---|
| worth shrinking | An encode should save 25% or more. |
| marginal | An encode should save 10 to 25%. |
| interlaced | Stored as half pictures, as TV and DVDs are. See [Interlaced video](#interlaced-video). |
| already lean | The bitrate is low already, or an encode would save less than 10%. |
| left alone | AV1, VP9 and other video HEVC doesn't beat, and Dolby Vision that no encode keeps right. |
| shrunk | Already encoded, by Kempt or with another x265 encode. |
| unreadable | The file couldn't be read. |

The saving shown is an estimate. **Test** encodes a few short scenes of one file for a closer number. It changes nothing.

**Keep pristine** keeps a title at full quality. Shrink then never touches it.

## The queue

**Queue** adds the files of a title that are worth shrinking or marginal. **Queue all worth shrinking** does the same for the whole list, marginal files included. Work starts when you press **Start** on the **Queue** tab.

- Files can be moved up and down, or removed.
- **Pause** holds the file in progress. **Stop** ends it and keeps it in the queue. **Stop after this file** lets it finish.
- The computer stays awake while it encodes.

## What happens to the original

**Settings, Shrink, After verify** has two choices:

- **Keep the original, put the new file up for review** (default). The new file waits in a `Shrink review` folder, at the root of the same drive on Windows and inside the library on Linux. Play it from the **Queue** tab, then press **Replace original** or **Discard** there. Both files take up room until you do.
- **Replace the original**. The original is deleted once the new file passes its check. This can't be undone.

A new file passes when it can be read, has the same length and holds HEVC video and audio. It also has to be smaller than the original, unless it was made SDR or deinterlaced. A file that fails is thrown away and the original stays.

Dolby Vision encodes, files made SDR and deinterlaced files always wait for your review.

## Quality

| Choice | Movies | TV |
|---|---|---|
| Higher quality | CRF 16 | CRF 18 |
| Balanced (default) | CRF 18 | CRF 20 |
| Smaller files | CRF 21 | CRF 23 |

Pick the numbers yourself for anything else. A lower CRF keeps more detail and makes a larger file. **Speed** is Slow by default. Faster ones make larger files.

## Audio and subtitles

By default every track stays, copied as it is. Under **Settings, Shrink** you can choose:

- the audio languages to keep. **Original language** is the one the show or movie was made in. The first one a file has plays by default.
- every audio track of a language or only the best one, and whether commentaries stay.
- whether to add an AC3 track when the main one is TrueHD, DTS, FLAC or PCM and no simpler one stays. This is on by default.
- the subtitle languages, and whether to keep all, one for each language or only the forced ones.

Forced subtitles stay with the audio in their language. A track without a language stays. When a file has none of your audio languages, Kempt asks what to keep before it is queued.

A library can have its own quality, audio and subtitles, with **Shrink** on its card under **Settings, Libraries**.

To drop tracks without encoding, see [Track removal](tracks.md).

## HDR

- **HDR10 and HLG** are kept.
- **Dolby Vision** is kept as profile 8.1, from MKV files that also hold an HDR10 picture. Others are left alone. On Linux this needs MKVToolNix.
- **To SDR** makes a version for screens without HDR. Open a title and press it on the file. After the review you can keep both files.

## Interlaced video

Interlaced video shows comb lines on movement when it is encoded as it is, so Shrink doesn't. **Deinterlace** encodes it with whole pictures instead. It is never part of **Queue all**.

- TV and camera recordings come out at twice the frame rate, 25 as 50, which keeps motion as smooth as on TV. No pictures are made up.
- Film on NTSC discs goes back to 24 frames per second.
- The new file can be larger than the original.

Some files don't say that they are interlaced. Kempt stops before encoding one when it finds comb lines.

## Files and formats

- MP4 files stay MP4. Everything else becomes MKV.
- Kempt works with MKV, MP4, M4V, AVI, DivX, MOV, TS, M2TS, MTS, WMV, ASF, WebM, FLV, MPG, MPEG, OGM, 3GP and RMVB. Copied DVD and Blu-ray folders and ISO files aren't listed.
- MP4 files tagged by iTunes or Subler lose their cast and rating tags.
- **Correct a shrunk file's name** changes words that no longer fit, such as `Remux` and `x264`. It is off by default. Radarr and Sonarr can take a renamed file for a new one and download it again.

## Scratch folder

Under **Settings, Shrink** you can pick a folder to encode from. Files are copied there first, so it needs room for them. Without one, files are read from the library drive.
