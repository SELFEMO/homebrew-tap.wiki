**English** · [简体中文](https://github.com/SELFEMO/homebrew-tap/wiki/Publishing-and-Maintenance-zh-CN) · [Software catalog](https://selfemo.github.io/homebrew-tap/?lang=en#software)

# Publishing and maintenance

## Publish from the application repository

The application owns its release assets and Ruby definitions. The tap hosts the definitions and generates the [Software catalog](https://selfemo.github.io/homebrew-tap/?lang=en#software). Configure `HOMEBREW_TAP_TOKEN` in the application repository with Contents read/write access limited to the tap and permission to push to its default branch. Never copy it into documentation or logs.

1. Create a draft release for the commit containing the intended workflow. For these projects use `release-vX.Y.Z` with the product version.
2. Upload all intended installers under the exact names expected by the workflow. Wait for every upload to finish and confirm the SHA-256 digests are available.
3. Publish the release with the prerelease option off. Check the application’s Homebrew job and its push step.
4. Inspect the files that arrived on [main](https://github.com/SELFEMO/homebrew-tap). Match the version, architecture, URLs and hashes to the release assets.
5. Check [Deploy Pages](https://github.com/SELFEMO/homebrew-tap/actions/workflows/deploy-pages.yml) and the English and Chinese versions of the website. Confirm installation separately before announcing availability.

## Application-specific rules

- [ClipAnchor](https://github.com/SELFEMO/ClipAnchor/blob/main/scripts/homebrew.mjs) matches the stable tag to the Cargo version. The macOS Cask requires both `ClipAnchor_macOS_arm64.dmg` and `ClipAnchor_macOS_x64.dmg`. The Linux Formula updates `ClipAnchor_Linux_arm64.deb` and `ClipAnchor_Linux_x64.deb` independently. If an upload is incomplete, its architecture keeps its previous version, URL and digest. Check both architectures even when the workflow succeeds.
- [Privacy Watermark Codec](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/.github/workflows/homebrew.yml) matches the tag to the Tauri configuration. Its single Cask requires four packages under the `privacy-watermark-codec-` prefix, ending in `macos-arm64.dmg`, `macos-x64.dmg`, `linux-arm64.deb` and `linux-x64.deb`. All four digests must be available before the workflow can update the Cask.

Both workflows use each GitHub asset’s SHA-256 digest. Publish a new patch release for a replacement installer. Keep the existing files under their original tag.

## Recover a late upload

Uploading an asset after [release publication](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#release) does not replay the event. Confirm the missing assets are now present. Avoid replacing published binaries under the same tag.

Open [Publish ClipAnchor to Homebrew](https://github.com/SELFEMO/ClipAnchor/actions/workflows/homebrew.yml) or [Update Homebrew Cask](https://github.com/SELFEMO/privacy_watermark_codec/actions/workflows/homebrew.yml). Choose **Run workflow**, select `main` and supply the published tag as `release_tag`. This uses current sync rules with the original tagged version. [Re-running an old job uses its original commit](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs).

If another project pushed first, inspect the latest tap and repeat the upstream sync. Never force-push. A catalog refresh cannot recover a missing recipe.

## Add software and refresh the catalog

Publish a lowercase token in `Casks/` or `Formula/`. Match the Cask token or Formula class to the filename. Include a literal version, description, homepage, release URL, digest and explicit OS and CPU constraints. Use the same token and repository across platforms for one product.

The [catalog parser](https://github.com/SELFEMO/homebrew-tap/blob/main/scripts/catalog.mjs) reads Ruby as text. Declare the target system with `depends_on :macos`, `depends_on :linux` or scoped `on_macos` and `on_linux` blocks. For a single asset, declare its architecture. For a multi-architecture Cask, pair each URL variant with its [platform-specific SHA-256](https://docs.brew.sh/Cask-Cookbook#handling-different-system-configurations).

In a dual-architecture Linux Formula, use `depends_on :linux` and place `url`, `version` and `sha256` in each of the [`on_arm` and `on_intel` blocks](https://docs.brew.sh/Formula-Cookbook#handling-different-system-configurations). The catalog groups identical versions and shows separate versions by processor when they differ. The recipe type determines `--cask` or `--formula` on every system. Icons and bilingual summaries live in `scripts/build-pages.mjs`.

Edit the rows between `<!-- catalog:start -->` and `<!-- catalog:end -->` in both READMEs when a product, target or command changes. Each row lists one recipe and system. Leave version numbers out. [Check README catalogs](https://github.com/SELFEMO/homebrew-tap/actions/workflows/check-catalog.yml) reports stale and expected rows on pushes to `main` and on pull requests. It never writes to the repository and runs independently of Pages.

From the tap root run with Node.js 24

```sh
node scripts/build-pages.mjs --offline
```

This checks both tables and builds `docs/catalog.js`, which Git ignores. Open `docs/index.html` to preview the site. Offline previews link to tagged releases without querying their assets.

Use **GitHub Actions** as the Pages source. Changes to recipes, site files or catalog scripts on `main` trigger **Deploy Pages**. It checks the exact release tag, asset URL, platform, architecture and SHA-256 before deployment. Failed queries, missing required assets or mismatches stop the build and leave the previous site online. To refresh extra downloads without a recipe change, run **Deploy Pages** manually on `main`.

---

[Documentation](https://github.com/SELFEMO/homebrew-tap/wiki/Home) · [Getting started](https://github.com/SELFEMO/homebrew-tap/wiki/Getting-Started) · [Software catalog](https://selfemo.github.io/homebrew-tap/?lang=en#software) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
