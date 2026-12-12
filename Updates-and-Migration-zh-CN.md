[English](https://github.com/SELFEMO/homebrew-tap/wiki/Updates-and-Migration) · **简体中文** · [软件目录](https://github.com/SELFEMO/homebrew-tap/blob/main/README.zh-CN.md#catalog)

# 更新与迁移

## 管理单个软件

将 `ITEM` 换成[软件目录](https://github.com/SELFEMO/homebrew-tap/blob/main/README.zh-CN.md#catalog)中 `brew install` 或 `brew install --cask` 后面的完整名称。先用 `brew update` 刷新 Homebrew 与配方索引，再按安装类型选择命令。

| 操作 | Cask | Formula |
| --- | --- | --- |
| 检查更新 | `brew outdated --cask ITEM` | `brew outdated --formula ITEM` |
| 升级 | `brew upgrade --cask ITEM` | `brew upgrade --formula ITEM` |
| 重装 | `brew reinstall --cask ITEM` | `brew reinstall --formula ITEM` |
| 卸载 | `brew uninstall --cask ITEM` | `brew uninstall --formula ITEM` |

单独执行 `brew upgrade` 可能升级所有符合条件的软件。应用内更新可能替换程序，却不会同步 Homebrew 的安装记录。通过 Homebrew 安装的软件建议继续用它升级。同版本重建时，产品版本可以保持不变，配方会单独记录修订号。

## 从 selfemo/clipanchor 迁移 ClipAnchor

先确认新目录已提供当前平台的安装命令，并且新来源已经通过安装验收。两项中有任何一项未确认，都请保留现有安装。

1. 用 `brew tap` 查看已注册来源。macOS 执行 `brew info --cask clipanchor`，Linux 执行 `brew info --formula clipanchor`。仅在来源确为 `selfemo/clipanchor` 时继续。
2. 完全退出 ClipAnchor，备份整个活动数据目录。macOS 请检查 `~/Library/Application Support/ClipAnchor`。Linux 请检查 `CLIPANCHOR_DATA_DIR` 或 [Linux 使用指南](https://github.com/SELFEMO/homebrew-tap/wiki/Linux-Guide-zh-CN) 中的默认路径。
3. **只执行当前平台对应的卸载命令。**

**macOS**

```sh
brew uninstall --cask selfemo/clipanchor/clipanchor
```

**Linux**

```sh
brew uninstall --formula selfemo/clipanchor/clipanchor
```

**请勿添加 `--zap`。** 它可能删除 macOS 上的 ClipAnchor 数据目录及登录辅助程序文件。

4. 确认没有其他已安装软件依赖旧源后，执行 `brew untap selfemo/clipanchor`。从[软件目录](https://github.com/SELFEMO/homebrew-tap/blob/main/README.zh-CN.md#catalog)复制新来源的安装命令。
5. 使用原数据位置启动应用，检查历史记录、偏好设置、语言包、资源和开机自启动。如果历史记录为空，请先退出并核实活动目录，再决定是否恢复数据。确认数据完整前保留备份。

---

[文档首页](https://github.com/SELFEMO/homebrew-tap/wiki/Home-zh-CN) · [故障排查](https://github.com/SELFEMO/homebrew-tap/wiki/Troubleshooting-zh-CN) · [软件目录](https://github.com/SELFEMO/homebrew-tap/blob/main/README.zh-CN.md#catalog) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
