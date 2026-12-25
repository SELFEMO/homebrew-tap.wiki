**English** · [简体中文](https://github.com/SELFEMO/homebrew-tap/wiki/Linux-Guide-zh-CN) · [Software catalog](https://selfemo.github.io/homebrew-tap/?lang=en#software)

# Linux guide

## Check the environment

Follow [Homebrew on Linux](https://docs.brew.sh/Homebrew-on-Linux), including the distribution prerequisites and `brew shellenv` instructions. In your desktop terminal run

```sh
uname -m
brew --prefix
```

Select Linux and your architecture in the [software catalog](https://selfemo.github.io/homebrew-tap/?lang=en#software). Choose ARM64 if `uname -m` reports `aarch64`. Keep the recipe type in the full command.

| Application | Architecture | Install |
| --- | --- | --- |
| ClipAnchor | ARM64 / x86_64 | `brew install --formula selfemo/tap/clipanchor` |
| Privacy Watermark Codec | ARM64 / x86_64 | `brew install --cask selfemo/tap/privacy-watermark-codec` |

## Launch Privacy Watermark Codec

The [Linux Cask](https://github.com/SELFEMO/homebrew-tap/blob/main/Casks/privacy-watermark-codec.rb) extracts a DEB and installs a desktop entry. Install your distribution’s GTK 3 and WebKitGTK 4.1 runtime libraries, then run `privacy-watermark-codec` in a graphical session.

## Launch ClipAnchor

The [Formula](https://github.com/SELFEMO/homebrew-tap/blob/main/Formula/clipanchor.rb) selects the ARM64 or x86_64 DEB, verifies the executable’s architecture and installs it under Homebrew’s prefix. Both processors use the same `--formula` command.

The desktop app uses the distribution’s GTK 3, WebKitGTK 4.1 and Ayatana AppIndicator libraries. Debian-family package names include `libgtk-3-0`, `libwebkit2gtk-4.1-0` and `libayatana-appindicator3-1`. Use your distribution’s equivalents.

Run this in a graphical session to see any loader errors.

```sh
clipanchor
```

The Formula installs icons and `share/applications/ClipAnchor.desktop` under its prefix. Locate it with `brew --prefix selfemo/tap/clipanchor`. If the desktop menu does not discover that directory, use the terminal launcher.

## Find the active data

The launcher honors `CLIPANCHOR_DATA_DIR`. Otherwise it uses `${XDG_DATA_HOME:-$HOME/.local/share}/ClipAnchor/data`. Check the active location in the app before copying data. Keep the same environment for desktop login and terminal launches to avoid opening different histories.

---

[Documentation](https://github.com/SELFEMO/homebrew-tap/wiki/Home) · [Updates and migration](https://github.com/SELFEMO/homebrew-tap/wiki/Updates-and-Migration) · [Software catalog](https://selfemo.github.io/homebrew-tap/?lang=en#software) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
