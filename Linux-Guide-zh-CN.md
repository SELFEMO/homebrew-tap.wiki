[English](https://github.com/SELFEMO/homebrew-tap/wiki/Linux-Guide) · **简体中文** · [软件目录](https://selfemo.github.io/homebrew-tap/?lang=zh#software)

# Linux 使用指南

## 检查运行环境

按 [Linux 版 Homebrew 指南](https://docs.brew.sh/Homebrew-on-Linux) 安装发行版所需工具，完成 `brew shellenv` 配置。在桌面终端中运行

```sh
uname -m
brew --prefix
```

在[软件目录](https://selfemo.github.io/homebrew-tap/?lang=zh#software)中选择 Linux 和你的处理器架构。若 `uname -m` 显示 `aarch64`，请选择 ARM64。复制命令时请保留配方类型。

| 软件 | 架构 | 安装命令 |
| --- | --- | --- |
| ClipAnchor | ARM64 / x86_64 | `brew install --formula selfemo/tap/clipanchor` |
| Privacy Watermark Codec | ARM64 / x86_64 | `brew install --cask selfemo/tap/privacy-watermark-codec` |

## 启动 Privacy Watermark Codec

[Linux Cask](https://github.com/SELFEMO/homebrew-tap/blob/main/Casks/privacy-watermark-codec.rb) 会解包 DEB 并安装桌面入口。请先安装发行版提供的 GTK 3 和 WebKitGTK 4.1 运行库，再在图形会话的终端中运行 `privacy-watermark-codec`。

## 启动 ClipAnchor

[Formula](https://github.com/SELFEMO/homebrew-tap/blob/main/Formula/clipanchor.rb) 会选择 ARM64 或 x86_64 对应的 DEB，核对可执行文件的架构后安装到 Homebrew 目录。两种架构使用同一条 `--formula` 命令。

桌面应用使用发行版的 GTK 3、WebKitGTK 4.1 和 Ayatana AppIndicator。Debian 系常见包名为 `libgtk-3-0`、`libwebkit2gtk-4.1-0` 和 `libayatana-appindicator3-1`。其他发行版请选用对应的运行库。

在图形会话的终端内启动，便于查看动态库加载错误。

```sh
clipanchor
```

配方会在软件安装前缀下放置图标及 `share/applications/ClipAnchor.desktop`。用 `brew --prefix selfemo/tap/clipanchor` 查找该前缀。桌面菜单没有发现此目录时，可直接从终端启动。

## 确认数据位置

启动脚本优先读取 `CLIPANCHOR_DATA_DIR`，未设置时使用 `${XDG_DATA_HOME:-$HOME/.local/share}/ClipAnchor/data`。复制数据前请在应用中确认实际位置。桌面登录和终端启动时应使用相同的环境设置，避免打开不同的历史记录。

---

[文档首页](https://github.com/SELFEMO/homebrew-tap/wiki/Home-zh-CN) · [更新与迁移](https://github.com/SELFEMO/homebrew-tap/wiki/Updates-and-Migration-zh-CN) · [软件目录](https://selfemo.github.io/homebrew-tap/?lang=zh#software) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
