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

- [ClipAnchor](https://github.com/SELFEMO/ClipAnchor/blob/main/scripts/homebrew.mjs) 核对正式标签与 Cargo 版本。macOS Cask 需要 `ClipAnchor_macOS_arm64.dmg` 和 `ClipAnchor_macOS_x64.dmg` 齐备。Linux Formula 分别更新 `ClipAnchor_Linux_arm64.deb` 和 `ClipAnchor_Linux_x64.deb`。缺包或上传未完成时，该架构保留原有的版本、URL 和摘要。工作流成功后也要分别核对两种架构。
- [Privacy Watermark Codec](https://github.com/SELFEMO/privacy_watermark_codec/blob/main/.github/workflows/homebrew.yml) 核对标签与 Tauri 配置。一份 Cask 需要四个安装包，文件名前缀均为 `privacy-watermark-codec-`，后缀分别为 `macos-arm64.dmg`、`macos-x64.dmg`、`linux-arm64.deb` 和 `linux-x64.deb`。四份摘要齐备后才能更新。

两个工作流都读取 GitHub 为每个资产提供的 SHA-256 摘要。修复安装包时请发布新补丁版本，保留原标签下的文件。

## 补传资产后恢复同步

[发布事件](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#release)发生后，补传资产不会自动重放事件。先确认缺失的资产已上传完成。避免在同一标签下替换已发布的安装包。

打开 [Publish ClipAnchor to Homebrew](https://github.com/SELFEMO/ClipAnchor/actions/workflows/homebrew.yml) 或 [Update Homebrew Cask](https://github.com/SELFEMO/privacy_watermark_codec/actions/workflows/homebrew.yml)，选择 **Run workflow** 和 `main` 分支，在 `release_tag` 中填写已发布的完整标签。该入口使用当前同步逻辑，读取原标签对应的源码版本。[重跑旧任务仍会使用原提交](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs)。

若其他项目先行发布导致推送被拒，请核实 Tap 最新内容，再重新执行相应的上游同步。禁止强推。重新生成目录无法补回未推送的配方。

## 接入软件与刷新目录

在 `Casks/` 或 `Formula/` 中以小写 token 命名文件。Cask 声明或 Formula 类名应与文件名对应。提供明确的版本、简介、主页、下载地址、摘要及系统与架构限制。同一产品的不同平台沿用相同的 token 和上游仓库。

[目录脚本](https://github.com/SELFEMO/homebrew-tap/blob/main/scripts/catalog.mjs) 静态读取 Ruby 文本。用 `depends_on :macos`、`depends_on :linux` 或分系统的 `on_macos`、`on_linux` 代码块声明目标系统。单个安装包需声明架构，多架构 Cask 按 URL 变体分别填写[对应平台的 SHA-256](https://docs.brew.sh/Cask-Cookbook#handling-different-system-configurations)。

双架构 Linux Formula 使用 `depends_on :linux`，在 [`on_arm` 和 `on_intel` 两个代码块](https://docs.brew.sh/Formula-Cookbook#handling-different-system-configurations)中分别填写 `url`、`version` 和 `sha256`。展厅合并同版信息，版本不同时会在对应架构旁标明版本。所有系统都按配方类型使用 `--cask` 或 `--formula`。图标和双语简介在 `scripts/build-pages.mjs` 中维护。

软件、平台或命令变化时，请手工更新两份 README 中 `<!-- catalog:start -->` 与 `<!-- catalog:end -->` 之间的表格。每行对应一份配方在一个系统上的安装方式，省略版本号。[双语目录检查](https://github.com/SELFEMO/homebrew-tap/actions/workflows/check-catalog.yml) 会在推送至 `main` 和提交拉取请求时列出过期行和预期行。它不写回仓库，独立于 Pages 部署运行。

在 Tap 根目录使用 Node.js 24 运行

```sh
node scripts/build-pages.mjs --offline
```

该命令检查两份表格并生成 Git 忽略的 `docs/catalog.js`。打开 `docs/index.html` 预览网站。离线模式保留对应标签的发布页链接，不查询发布资产。

将 Pages 发布源设为 **GitHub Actions**。`main` 上的配方、网站文件或目录脚本变化会触发 **Deploy Pages**。部署前会核对发布标签、资产 URL、系统、架构和 SHA-256。查询失败、必要资产缺失或信息不符时，构建会停止，线上保留上一版展厅。如果只补传了额外的安装包，配方没有变化，可在 `main` 手动运行 **Deploy Pages**。

---

[文档首页](https://github.com/SELFEMO/homebrew-tap/wiki/Home-zh-CN) · [快速入门](https://github.com/SELFEMO/homebrew-tap/wiki/Getting-Started-zh-CN) · [软件目录](https://selfemo.github.io/homebrew-tap/?lang=zh#software) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
