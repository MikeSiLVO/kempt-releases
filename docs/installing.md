# Installing

[Back to the overview](../README.md)

Download the file for your system from **Assets** in the [newest release](https://github.com/MikeSiLVO/kempt-releases/releases).

| System | File |
|---|---|
| Windows 10 or 11, 64-bit | `Kempt-v…-Windows-x64-setup.exe` |
| Debian 12, Ubuntu 22.04 or later, 64-bit | `Kempt-v…-Linux-x64.deb` |
| Other Linux from the same time or later, 64-bit | `Kempt-v…-Linux-x64.AppImage` |
| Linux on ARM64 | `Kempt-v…-Linux-arm64.deb` or `.AppImage` |

`SHA256SUMS` in each release lists the checksum of every file.

There is no macOS version yet. If you want one and can test it, say so in an [issue](https://github.com/MikeSiLVO/kempt-releases/issues).

## Windows

The installer isn't signed, so "Windows protected your PC" appears. Choose **More info**, then **Run anyway**.

Everything Kempt needs is in the installer, except Microsoft's WebView2. When a Windows 10 PC doesn't have it, the installer downloads it.

## Debian and Ubuntu

```
sudo apt install ./Kempt-v…-Linux-x64.deb
```

This also installs MKVToolNix.

## AppImage

Make it executable and start it.

```
chmod +x Kempt-v…-Linux-x64.AppImage
./Kempt-v…-Linux-x64.AppImage
```

- If it finds no `fusermount`, install the `fuse3` package.
- Install the `mkvtoolnix` package yourself. Metadata fixes, track removal from MKV files and Dolby Vision encodes need it. Everything else works without it.

## Linux notes

- Linux is experimental. It has been tested far less than Windows.
- If the window stays blank, start Kempt with `WEBKIT_DISABLE_DMABUF_RENDERER=1` set.
- Keeping the computer awake [while Shrink encodes](shrink.md#the-queue) needs systemd. The desktop can refuse to suspend until the encode ends or is paused.

## New versions

Kempt doesn't look for new versions by itself. To hear about them, choose **Watch**, **Custom**, **Releases** at the top of the [Kempt page](https://github.com/MikeSiLVO/kempt-releases) on GitHub. Install a new version over the old one. Your settings, libraries and history stay.

## Where Kempt keeps its files

| System | Settings | Library index and history |
|---|---|---|
| Windows | `%APPDATA%\app.kempt.desktop` | `%APPDATA%\app.kempt.desktop` |
| Linux | `~/.config/app.kempt.desktop` | `~/.local/share/app.kempt.desktop` |

Close Kempt before you copy or restore them.
