**English** · [简体中文](https://github.com/SELFEMO/homebrew-tap/wiki/Getting-Started-zh-CN) · [Software catalog](https://selfemo.github.io/homebrew-tap/?lang=en#software)

# Getting started

A **tap** is a Git repository of Homebrew definitions. The short name `selfemo/tap` points to [SELFEMO/homebrew-tap](https://github.com/SELFEMO/homebrew-tap).

## 1. Prepare the shell

Follow the [official installer](https://brew.sh/) and its printed next steps. Open a new terminal and run

```sh
brew --version
brew --prefix
```

The first command prints the installed Homebrew version. The second shows where Homebrew manages packages. If your shell cannot find `brew`, finish the installer’s PATH setup for that shell.

## 2. Review the source

Open the [Software catalog](https://selfemo.github.io/homebrew-tap/?lang=en#software) and identify the package name. Find the corresponding file in the [Cask](https://github.com/SELFEMO/homebrew-tap/tree/main/Casks) or [Formula](https://github.com/SELFEMO/homebrew-tap/tree/main/Formula) directory. Check the upstream URL, the file it downloads and any installation steps. Homebrew recipes contain executable Ruby. Run the complete install command for your platform to register the tap as needed and trust only that item.

## 3. Manage trust separately

To register the repository and see existing trust decisions, use

```sh
brew tap selfemo/tap
brew tap
brew trust
```

For a short-name install, first replace `ITEM` with the full canonical name from the catalog. Use `brew trust --cask ITEM` for a Cask or `brew trust --formula ITEM` for a Formula. A short name may be ambiguous across taps.

`brew trust selfemo/tap` covers every current and future recipe and external command in this tap. To withdraw that grant use `brew untrust selfemo/tap`. Review individual grants with `brew trust`. [Homebrew trust reference](https://docs.brew.sh/Tap-Trust)

## 4. Confirm installation

Use `brew info --cask ITEM` or `brew info --formula ITEM` to review the source and installed version. For launch instructions see [macOS guide](https://github.com/SELFEMO/homebrew-tap/wiki/macOS-Guide) or [Linux guide](https://github.com/SELFEMO/homebrew-tap/wiki/Linux-Guide).

---

[Documentation](https://github.com/SELFEMO/homebrew-tap/wiki/Home) · [macOS guide](https://github.com/SELFEMO/homebrew-tap/wiki/macOS-Guide) · [Software catalog](https://selfemo.github.io/homebrew-tap/?lang=en#software) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
