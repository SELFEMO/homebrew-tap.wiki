[English](https://github.com/SELFEMO/homebrew-tap/wiki/macOS-Guide) · **简体中文** · [软件目录](https://github.com/SELFEMO/homebrew-tap/blob/main/README.zh-CN.md#catalog)

# macOS 使用指南

## 选择正确的安装包

打开 **苹果菜单 → 关于本机**。看到“芯片”及 Apple 芯片型号时，选择 Apple Silicon。看到“处理器”及 Intel 型号时，选择 Intel。[Apple 机型识别指南](https://support.apple.com/zh-cn/116943)

请在[软件目录](https://github.com/SELFEMO/homebrew-tap/blob/main/README.zh-CN.md#catalog)中找到对应平台。上游额外提供某个架构的 DMG，并不表示 Cask 已支持该架构。另请核对 [Homebrew 系统要求](https://docs.brew.sh/Installation)。

## 安装与首次打开

1. 查看 Cask，执行目录中的安装命令。Homebrew 选择配方指定的资产，校验下载内容，再从磁盘映像中安装应用。
2. 在“应用程序”中打开软件。如果之前手动安装过同名应用，请先确认位置并备份数据，再处理冲突。
3. 将 `ITEM` 换成完整软件名。用 `brew info --cask ITEM` 查看详情，用 `brew list --cask` 查看由 Homebrew 管理的应用。

## macOS 阻止启动时

校验值用于确认下载内容与配方一致。Developer ID 用于识别发布者，公证则是 Apple 提供的另一项检查。缺少签名或公证时，Gatekeeper 可能阻止首次打开。

先确认项目来源与对应发布版本，再参阅 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。若提示恶意软件或下载内容损坏，请停止操作，反馈时附上脱敏后的完整提示。

## 卸载前保护数据

先退出应用。备份 ClipAnchor 正在使用的数据目录，或妥善保存 Privacy Watermark Codec 使用的密钥与原始媒体。使用深度清理选项前，请查看 Cask 的 `zap` 段落。普通卸载及迁移步骤见 [更新与迁移](https://github.com/SELFEMO/homebrew-tap/wiki/Updates-and-Migration-zh-CN)。

---

[文档首页](https://github.com/SELFEMO/homebrew-tap/wiki/Home-zh-CN) · [Linux 使用指南](https://github.com/SELFEMO/homebrew-tap/wiki/Linux-Guide-zh-CN) · [软件目录](https://github.com/SELFEMO/homebrew-tap/blob/main/README.zh-CN.md#catalog) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
