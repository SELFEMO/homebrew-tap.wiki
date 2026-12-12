**English** · [简体中文](https://github.com/SELFEMO/homebrew-tap/wiki/Troubleshooting-zh-CN) · [Software catalog](https://selfemo.github.io/homebrew-tap/?lang=en#software)

# Troubleshooting

## Homebrew cannot find a command or package

| Symptom | First check |
| --- | --- |
| Shell cannot find `brew` | Complete the installer’s shell setup and open a new terminal. See [Getting started](https://github.com/SELFEMO/homebrew-tap/wiki/Getting-Started). |
| Cannot add the tap | Open [the repository](https://github.com/SELFEMO/homebrew-tap) and check GitHub connectivity. Use `brew tap` to list registered taps. |
| Package not found | Run `brew update`. Compare the full name and package type with the [Software catalog](https://selfemo.github.io/homebrew-tap/?lang=en#software). |
| Trust required | Review the recipe, then use the item-specific trust command in [Getting started](https://github.com/SELFEMO/homebrew-tap/wiki/Getting-Started). |
| Wrong architecture | Compare About This Mac or `uname -m` with the catalog. A separate upstream download may target another CPU. |

## Download or checksum failure

For a 404, compare the recipe’s release tag and asset name with the upstream Releases page. For a SHA-256 mismatch, stop. Record the expected and actual hashes. Run `brew update` and inspect the current recipe before retrying. If the mismatch persists, report it. Never suppress verification or replace a checksum with the one from a failed download.

## The app does not start

- **macOS** — Record the exact alert and follow [macOS guide](https://github.com/SELFEMO/homebrew-tap/wiki/macOS-Guide). If the app is already present, check whether another copy was installed manually.
- **Linux** — Start from a graphical terminal. Match missing library names to the runtime requirements in [Linux guide](https://github.com/SELFEMO/homebrew-tap/wiki/Linux-Guide). If only the menu entry is missing, inspect the installed desktop file.
- **Empty ClipAnchor history** — Check the active data path before copying or deleting files. See [Updates and migration](https://github.com/SELFEMO/homebrew-tap/wiki/Updates-and-Migration).

## Versions disagree

Compare the upstream release, the [Cask](https://github.com/SELFEMO/homebrew-tap/tree/main/Casks) or [Formula](https://github.com/SELFEMO/homebrew-tap/tree/main/Formula) in the tap and local `brew info` output in that order. A failed upstream job leaves the recipe unchanged. If the website lags behind the recipe, check [Deploy Pages](https://github.com/SELFEMO/homebrew-tap/actions/workflows/deploy-pages.yml). An in-app update may change only the application.

## Report a problem

For distribution issues send the OS, CPU, `brew --version`, package name, source, command and redacted error to Tap Issues. For app behavior use the upstream project link. Remove tokens, personal paths, clipboard history, media, passwords and key files.

---

[Documentation](https://github.com/SELFEMO/homebrew-tap/wiki/Home) · [Publishing and maintenance](https://github.com/SELFEMO/homebrew-tap/wiki/Publishing-and-Maintenance) · [Software catalog](https://selfemo.github.io/homebrew-tap/?lang=en#software) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
