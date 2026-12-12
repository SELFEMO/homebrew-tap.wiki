[English](https://github.com/SELFEMO/homebrew-tap/wiki/Linux-Guide) · **简体中文** · [软件目录](https://github.com/SELFEMO/homebrew-tap/blob/main/README.zh-CN.md#catalog)

# Linux 使用指南

## 检查运行环境

按 [Linux 版 Homebrew 指南](https://docs.brew.sh/Homebrew-on-Linux) 安装发行版所需工具，完成 `brew shellenv` 配置。在桌面终端中运行

```sh
uname -m
brew --prefix
```

对照[软件目录](https://github.com/SELFEMO/homebrew-tap/blob/main/README.zh-CN.md#catalog)确认处理器架构，复制匹配的安装命令。安装 Formula 后，将 `ITEM` 换成完整软件名，用 `brew info --formula ITEM` 查看运行说明。

## 启动 ClipAnchor

[Formula](https://github.com/SELFEMO/homebrew-tap/blob/main/Formula/clipanchor.rb) 将 DEB 解包到 Homebrew 安装目录。桌面应用使用发行版的 GTK 3、WebKitGTK 4.1 和 Ayatana AppIndicator。Debian 系常见包名为 `libgtk-3-0`、`libwebkit2gtk-4.1-0` 和 `libayatana-appindicator3-1`。其他发行版请选用对应的运行库。

在图形会话的终端内启动，便于查看动态库加载错误。

```sh
clipanchor
```

配方会在软件安装前缀下放置图标及 `share/applications/ClipAnchor.desktop`。用 `brew --prefix selfemo/tap/clipanchor` 查找该前缀。桌面菜单没有发现此目录时，可直接从终端启动。

## 确认数据位置

启动脚本优先读取 `CLIPANCHOR_DATA_DIR`，未设置时使用 `${XDG_DATA_HOME:-$HOME/.local/share}/ClipAnchor/data`。复制数据前请在应用中确认实际位置。桌面登录和终端启动时应使用相同的环境设置，避免打开不同的历史记录。

---

[文档首页](https://github.com/SELFEMO/homebrew-tap/wiki/Home-zh-CN) · [更新与迁移](https://github.com/SELFEMO/homebrew-tap/wiki/Updates-and-Migration-zh-CN) · [软件目录](https://github.com/SELFEMO/homebrew-tap/blob/main/README.zh-CN.md#catalog) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
