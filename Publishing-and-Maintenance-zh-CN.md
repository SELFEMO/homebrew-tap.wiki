[English](https://github.com/SELFEMO/homebrew-tap/wiki/Publishing-and-Maintenance) · **简体中文** · [软件目录](https://selfemo.github.io/homebrew-tap/?lang=zh#software)

# 发布与维护

## 从应用仓库发布

应用项目负责发布资产与 Ruby 配方。Tap 托管配方并生成[软件目录](https://selfemo.github.io/homebrew-tap/?lang=zh#software)。请在应用仓库中配置 `HOMEBREW_TAP_TOKEN`，仅为目标 Tap 授予 Contents 读写权限，并确保可推送至默认分支。不要将令牌写入文档或日志。

1. 选择包含预期工作流的提交，创建发布草稿。这两个项目使用与产品版本对应的 `release-vX.Y.Z` 标签。
2. 按工作流要求的文件名上传计划发布的所有安装包。等待全部上传完成，并确认 SHA-256 摘要可用。
3. 关闭预发布选项，发布正式版。检查应用仓库 Homebrew 工作流及推送步骤。
4. 查看 [main](https://github.com/SELFEMO/homebrew-tap) 实际收到的文件，对照发布资产核实版本、架构、下载地址与摘要。
5. 查看 [Deploy Pages](https://github.com/SELFEMO/homebrew-tap/actions/workflows/deploy-pages.yml) 和中英文软件展厅。对外宣布可用前另行完成安装验收。

## 各项目的发布规则

- [ClipAnchor](https://github.com/SELFEMO/ClipAnchor/blob/main/scripts/homebrew.mjs) 核对标签与 Cargo 版本，分别处理 `ClipAnchor_macOS_arm64.dmg` 和 `ClipAnchor_Linux_x64.deb`。若两端均计划发布，请分别核对配方。当前 main 工作流读取 GitHub 摘要，无需 `SHA256SUMS`。标签加 `-rebuild` 后，Cask 版本为 `X.Y.Z,1`，Formula 增加 `revision 1`。
- [Privacy Watermark Codec](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/.github/workflows/homebrew.yml) 需要同时提供 `privacy-watermark-codec-macos-arm64.dmg` 和 `privacy-watermark-codec-macos-x64.dmg`，两个架构各用独立摘要，共用一份 Cask。额外上传资产不会自动生成其他配方。

## 补传资产后恢复同步

[发布事件](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#release)发生后，补传资产不会自动重放事件。先确认缺失的资产已上传完成。避免在同一标签下替换已发布的安装包。

- ClipAnchor 打开 [Publish ClipAnchor to Homebrew](https://github.com/SELFEMO/ClipAnchor/actions/workflows/homebrew.yml)，选择 **Run workflow**，分支选择 `main`，在 `release_tag` 中填写已有的完整标签。该入口使用当前同步脚本，从原标签读取 Cargo 版本。
- 水印项目打开对应发布的 [Update Homebrew Cask](https://github.com/SELFEMO/privacy_watermark_codec/actions/workflows/homebrew.yml) 失败记录，选择 **Re-run failed jobs**。任务会重新读取资产。[重跑仍使用原提交](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs)。
- 若其他项目先行发布导致推送被拒，请核实 Tap 最新内容，再重新执行相应的上游同步。禁止强推。重新生成目录无法补回未推送的配方。

## 接入软件与刷新目录

在 `Casks/` 或 `Formula/` 中以小写 token 命名文件。Cask 声明或 Formula 类名应与文件名对应。提供明确的版本、简介、主页、下载地址、摘要及系统与架构限制。同一产品的不同平台沿用相同的 token 和上游仓库。

生成器静态读取 Ruby 文本。复杂条件可能导致网站省略安装命令，请核对配方与 `scripts/catalog.mjs` 的解析逻辑。可在该脚本的 `translations` 中添加中文简介，缺少翻译时沿用原文。

在 Tap 根目录使用 Node.js 24 运行

```sh
node scripts/build-pages.mjs --offline
```

打开 `docs/index.html` 预览网站。离线构建不会查询发布资产，生成的 `docs/catalog.js` 已由 Git 忽略。

将 Pages 发布源设为 **GitHub Actions**。`main` 上的配方、网站文件或目录脚本变化会触发 **Deploy Pages**。工作流按配方对应的标签查询发布资产并部署网站。如果只补传了安装包，配方没有变化，可在 `main` 手动运行该工作流。使用方式变化时，手动更新双语 README 和独立 Wiki。

---

[文档首页](https://github.com/SELFEMO/homebrew-tap/wiki/Home-zh-CN) · [快速入门](https://github.com/SELFEMO/homebrew-tap/wiki/Getting-Started-zh-CN) · [软件目录](https://selfemo.github.io/homebrew-tap/?lang=zh#software) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
