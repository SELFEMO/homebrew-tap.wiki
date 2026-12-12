**English** · [简体中文](https://github.com/SELFEMO/homebrew-tap/wiki/Updates-and-Migration-zh-CN) · [Software catalog](https://github.com/SELFEMO/homebrew-tap/blob/main/README.md#catalog)

# Updates and migration

## Manage one package

Use the full name after `brew install` or `brew install --cask` in the [Software catalog](https://github.com/SELFEMO/homebrew-tap/blob/main/README.md#catalog) in place of `ITEM`. Run `brew update` to refresh Homebrew and tap definitions. Choose the column for your installed package.

| Task | Cask | Formula |
| --- | --- | --- |
| Check | `brew outdated --cask ITEM` | `brew outdated --formula ITEM` |
| Upgrade | `brew upgrade --cask ITEM` | `brew upgrade --formula ITEM` |
| Reinstall | `brew reinstall --cask ITEM` | `brew reinstall --formula ITEM` |
| Remove | `brew uninstall --cask ITEM` | `brew uninstall --formula ITEM` |

A bare `brew upgrade` can change all eligible packages. An in-app update may replace the executable without updating Homebrew’s receipt. Prefer Homebrew upgrades for installations it manages. For a rebuild, the recipe can change its revision while the product version stays the same.

## Move ClipAnchor from selfemo/clipanchor

First confirm your platform has an install command in the new catalog and the new distribution has passed installation checks. Keep your existing installation if either is missing.

1. Run `brew tap` and inspect `brew info --cask clipanchor` on macOS or `brew info --formula clipanchor` on Linux. Continue only for an installation from `selfemo/clipanchor`.
2. Quit ClipAnchor completely. Back up the entire active data directory. On macOS check `~/Library/Application Support/ClipAnchor`. On Linux check `CLIPANCHOR_DATA_DIR` or the default in [Linux guide](https://github.com/SELFEMO/homebrew-tap/wiki/Linux-Guide).
3. Remove the old package using **only the command for your platform**.

**macOS**

```sh
brew uninstall --cask selfemo/clipanchor/clipanchor
```

**Linux**

```sh
brew uninstall --formula selfemo/clipanchor/clipanchor
```

**Do not add `--zap`.** It can delete the ClipAnchor data folder and login agent on macOS.

4. If no other installed packages need the old tap, run `brew untap selfemo/clipanchor`. Copy the new install command from the [Software catalog](https://github.com/SELFEMO/homebrew-tap/blob/main/README.md#catalog).
5. Start the app with the same data location. Check history, preferences, language packs, resources and login startup. If the history looks empty, quit and verify the active folder before restoring anything. Keep the backup until you have checked your data.

---

[Documentation](https://github.com/SELFEMO/homebrew-tap/wiki/Home) · [Troubleshooting](https://github.com/SELFEMO/homebrew-tap/wiki/Troubleshooting) · [Software catalog](https://github.com/SELFEMO/homebrew-tap/blob/main/README.md#catalog) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
