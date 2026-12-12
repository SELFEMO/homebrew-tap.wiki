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

- [ClipAnchor](https://github.com/SELFEMO/ClipAnchor/blob/main/scripts/homebrew.mjs) checks the tag against Cargo and handles `ClipAnchor_macOS_arm64.dmg` and `ClipAnchor_Linux_x64.deb` independently. Inspect both recipes if both packages were intended. The current main workflow uses GitHub digests and does not require `SHA256SUMS`. A `-rebuild` tag produces Cask version `X.Y.Z,1` and Formula `revision 1`.
- [Privacy Watermark Codec](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/.github/workflows/homebrew.yml) needs both `privacy-watermark-codec-macos-arm64.dmg` and `privacy-watermark-codec-macos-x64.dmg` for its single Cask. Each architecture has its own digest. Additional assets do not automatically create recipes.

## Recover a late upload

Uploading an asset after [release publication](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#release) does not replay the event. Confirm the missing assets are now present. Avoid replacing published binaries under the same tag.

- For ClipAnchor open [Publish ClipAnchor to Homebrew](https://github.com/SELFEMO/ClipAnchor/actions/workflows/homebrew.yml), choose **Run workflow**, select `main` and supply the existing tag as `release_tag`. This uses the current sync script and reads Cargo metadata from the tag.
- For the watermark app open the failed [Update Homebrew Cask](https://github.com/SELFEMO/privacy_watermark_codec/actions/workflows/homebrew.yml) run for that release and choose **Re-run failed jobs**. The job reads the assets again. [Re-runs use the original commit](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs).
- If a push was rejected because another project published first, inspect the latest tap and repeat the relevant upstream sync. Never force-push. A catalog refresh cannot recover a missing recipe.

## Add software and refresh the catalog

Publish a lowercase token in `Casks/` or `Formula/`. Match the Cask token or Formula class to the filename. Include a literal version, description, homepage, release URL, digest and explicit OS and CPU constraints. Use the same token and repository across platforms for one product.

The generator reads Ruby as text. Complex conditions may prevent an install command from appearing. Inspect the recipe and the parser in `scripts/catalog.mjs`. Add optional Chinese descriptions to `translations` there. Without a translation the original description remains visible.

From the tap root run with Node.js 24

```sh
node scripts/build-pages.mjs --offline
```

Open `docs/index.html` to preview the site. Offline builds skip release asset queries. The generated `docs/catalog.js` is ignored by Git.

Use **GitHub Actions** as the Pages source. Changes to recipes, site files or the catalog scripts on `main` trigger **Deploy Pages**. It queries the matching release tags and publishes the site. If assets change without a recipe update, run that workflow manually on `main`. Both READMEs and the independent Wiki are edited by hand when instructions change.

---

[Documentation](https://github.com/SELFEMO/homebrew-tap/wiki/Home) · [Getting started](https://github.com/SELFEMO/homebrew-tap/wiki/Getting-Started) · [Software catalog](https://selfemo.github.io/homebrew-tap/?lang=en#software) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
