**English** · [简体中文](https://github.com/SELFEMO/homebrew-tap/wiki/macOS-Guide-zh-CN) · [Software catalog](https://github.com/SELFEMO/homebrew-tap/blob/main/README.md#catalog)

# macOS guide

## Choose the right build

Go to **Apple menu → About This Mac**. A **Chip** entry identifies Apple silicon. An Intel Mac lists **Processor**. [Apple’s identification guide](https://support.apple.com/en-us/116943)

Find the matching row in the [Software catalog](https://github.com/SELFEMO/homebrew-tap/blob/main/README.md#catalog). The existence of another DMG in a release does not establish support in a Cask. Check [Homebrew’s system requirements](https://docs.brew.sh/Installation) separately.

## Install and open

1. Inspect the Cask and run its catalog command. Homebrew selects the configured asset, checks the download and installs the app from the disk image.
2. Open Applications and start the app. If you already installed a copy by hand, check its location and back up user data before resolving a conflict.
3. Replace `ITEM` with the full package name. `brew info --cask ITEM` shows package details and `brew list --cask` lists managed Casks.

## If macOS blocks the app

A checksum checks the download against the recipe. Developer ID identifies a publisher and notarization is a separate Apple check. Gatekeeper may block first launch when signing or notarization is missing.

Verify the project and release before following [Apple’s instructions](https://support.apple.com/en-us/102445). Stop if macOS reports malware or a damaged download. Include the exact alert in a report after removing private details.

## Before removing an app

Quit the app. Back up ClipAnchor’s active data folder or any keys and original media used with Privacy Watermark Codec. Review the Cask’s `zap` section before using cleanup options. See [Updates and migration](https://github.com/SELFEMO/homebrew-tap/wiki/Updates-and-Migration) for ordinary removal and migration.

---

[Documentation](https://github.com/SELFEMO/homebrew-tap/wiki/Home) · [Linux guide](https://github.com/SELFEMO/homebrew-tap/wiki/Linux-Guide) · [Software catalog](https://github.com/SELFEMO/homebrew-tap/blob/main/README.md#catalog) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
