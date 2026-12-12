[English](https://github.com/SELFEMO/homebrew-tap/wiki/Getting-Started) · **简体中文** · [软件目录](https://selfemo.github.io/homebrew-tap/?lang=zh#software)

# 快速入门

**Tap** 是存放 Homebrew 配方的 Git 仓库。短名称 `selfemo/tap` 对应 [SELFEMO/homebrew-tap](https://github.com/SELFEMO/homebrew-tap)。

## 1. 准备终端环境

按照 [Homebrew 官网](https://brew.sh/zh-cn/) 的步骤安装，完成安装器最后显示的环境配置。打开新终端并运行

```sh
brew --version
brew --prefix
```

第一条命令显示 Homebrew 版本，第二条显示安装前缀。如果找不到 `brew`，请按安装器提示为当前 Shell 配置 PATH。

## 2. 核实软件来源

打开[软件目录](https://selfemo.github.io/homebrew-tap/?lang=zh#software)，确认软件名称后，在 [Cask](https://github.com/SELFEMO/homebrew-tap/tree/main/Casks) 或 [Formula](https://github.com/SELFEMO/homebrew-tap/tree/main/Formula) 目录中打开对应配方，查看上游地址、下载文件和安装步骤。配方中含有会执行的 Ruby 代码。确认来源可信后，直接复制对应平台的完整安装命令，Homebrew 会按需注册 Tap 并仅信任该软件。

## 3. 单独管理信任

如需预先注册并查看授权，请执行

```sh
brew tap selfemo/tap
brew tap
brew trust
```

使用短名称安装前，先把 `ITEM` 换成目录安装命令中的完整名称。Cask 用 `brew trust --cask ITEM` 授权，Formula 用 `brew trust --formula ITEM` 授权。不同来源有同名软件时，建议保留完整名称。

`brew trust selfemo/tap` 覆盖仓库当前及未来的所有配方和外部命令。可用 `brew untrust selfemo/tap` 撤销整仓授权，再用 `brew trust` 查看单项授权。[官方信任机制](https://docs.brew.sh/Tap-Trust)

## 4. 确认安装结果

通过 `brew info --cask ITEM` 或 `brew info --formula ITEM` 核对来源和已安装版本。启动步骤请参阅 [macOS 使用指南](https://github.com/SELFEMO/homebrew-tap/wiki/macOS-Guide-zh-CN) 或 [Linux 使用指南](https://github.com/SELFEMO/homebrew-tap/wiki/Linux-Guide-zh-CN)。

---

[文档首页](https://github.com/SELFEMO/homebrew-tap/wiki/Home-zh-CN) · [macOS 使用指南](https://github.com/SELFEMO/homebrew-tap/wiki/macOS-Guide-zh-CN) · [软件目录](https://selfemo.github.io/homebrew-tap/?lang=zh#software) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
