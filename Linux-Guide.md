**English** · [简体中文](https://github.com/SELFEMO/homebrew-tap/wiki/Linux-Guide-zh-CN) · [Software catalog](https://github.com/SELFEMO/homebrew-tap/blob/main/README.md#catalog)

# Linux guide

## Check the environment

Follow [Homebrew on Linux](https://docs.brew.sh/Homebrew-on-Linux), including the distribution prerequisites and `brew shellenv` instructions. In your desktop terminal run

```sh
uname -m
brew --prefix
```

Compare the architecture with the [Software catalog](https://github.com/SELFEMO/homebrew-tap/blob/main/README.md#catalog). Run the matching install command. For a Formula, `brew info --formula ITEM` shows installation notes when you replace `ITEM` with its full name.

## Launch ClipAnchor

The [Formula](https://github.com/SELFEMO/homebrew-tap/blob/main/Formula/clipanchor.rb) extracts a DEB into Homebrew’s installation tree. The desktop app uses the distribution’s GTK 3, WebKitGTK 4.1 and Ayatana AppIndicator libraries. Debian-family package names include `libgtk-3-0`, `libwebkit2gtk-4.1-0` and `libayatana-appindicator3-1`. Use your distribution’s equivalents.

Run this in a graphical session to see any loader errors.

```sh
clipanchor
```

The Formula installs icons and `share/applications/ClipAnchor.desktop` under its prefix. Locate it with `brew --prefix selfemo/tap/clipanchor`. If the desktop menu does not discover that directory, use the terminal launcher.

## Find the active data

The launcher honors `CLIPANCHOR_DATA_DIR`. Otherwise it uses `${XDG_DATA_HOME:-$HOME/.local/share}/ClipAnchor/data`. Check the active location in the app before copying data. Keep the same environment for desktop login and terminal launches to avoid opening different histories.

---

[Documentation](https://github.com/SELFEMO/homebrew-tap/wiki/Home) · [Updates and migration](https://github.com/SELFEMO/homebrew-tap/wiki/Updates-and-Migration) · [Software catalog](https://github.com/SELFEMO/homebrew-tap/blob/main/README.md#catalog) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
