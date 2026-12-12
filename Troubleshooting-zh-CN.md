[English](https://github.com/SELFEMO/homebrew-tap/wiki/Troubleshooting) · **简体中文** · [软件目录](https://selfemo.github.io/homebrew-tap/?lang=zh#software)

# 故障排查

## 找不到命令或软件

| 现象 | 优先检查 |
| --- | --- |
| 终端找不到 `brew` | 完成安装器提示的 Shell 配置，重开终端。参阅[快速入门](https://github.com/SELFEMO/homebrew-tap/wiki/Getting-Started-zh-CN)。 |
| 无法注册 Tap | 打开[仓库](https://github.com/SELFEMO/homebrew-tap)确认 GitHub 可访问。用 `brew tap` 查看已注册来源。 |
| 找不到软件 | 执行 `brew update`，对照[软件目录](https://selfemo.github.io/homebrew-tap/?lang=zh#software)核实完整名称和安装类型。 |
| 提示未信任 | 查看配方，再按[快速入门](https://github.com/SELFEMO/homebrew-tap/wiki/Getting-Started-zh-CN)中的单项授权方式操作。 |
| 架构不匹配 | 对照“关于本机”或 `uname -m` 的结果。上游单独提供的下载可能面向其他 CPU。 |

## 下载或校验失败

遇到 404，请核对配方中的标签、文件名与上游 Releases 页面。SHA-256 不一致时请停止安装，记录预期值和实际值。执行 `brew update` 并检查最新配方后再决定是否重试。若仍不一致，请反馈问题。不要跳过校验或用失败下载的摘要替换配方中的值。

## 应用无法启动

- **macOS** — 记录完整系统提示并参阅 [macOS 使用指南](https://github.com/SELFEMO/homebrew-tap/wiki/macOS-Guide-zh-CN)。若提示应用已存在，检查是否曾手动安装其他副本。
- **Linux** — 在图形会话的终端中启动，按 [Linux 使用指南](https://github.com/SELFEMO/homebrew-tap/wiki/Linux-Guide-zh-CN) 核实缺少的运行库。若仅缺少菜单入口，请检查已安装的桌面文件。
- **ClipAnchor 历史记录为空** — 复制或删除文件前先确认当前数据路径。参阅[更新与迁移](https://github.com/SELFEMO/homebrew-tap/wiki/Updates-and-Migration-zh-CN)。

## 版本不一致

按顺序对比上游发布、Tap 中的 [Cask](https://github.com/SELFEMO/homebrew-tap/tree/main/Casks) 或 [Formula](https://github.com/SELFEMO/homebrew-tap/tree/main/Formula)和本地 `brew info` 输出。上游工作流失败时配方可能仍为旧版。配方已更新但目录未同步时，查看 [Deploy Pages](https://github.com/SELFEMO/homebrew-tap/actions/workflows/deploy-pages.yml)。应用内更新则可能只改变应用本身。

## 如何反馈

分发问题请在 Tap Issues 提供系统、CPU、`brew --version`、软件名、来源、执行命令和脱敏错误。功能问题请通过目录中的项目链接反馈。请移除令牌、个人路径、剪贴板历史、媒体、密码及密钥文件。

---

[文档首页](https://github.com/SELFEMO/homebrew-tap/wiki/Home-zh-CN) · [发布与维护](https://github.com/SELFEMO/homebrew-tap/wiki/Publishing-and-Maintenance-zh-CN) · [软件目录](https://selfemo.github.io/homebrew-tap/?lang=zh#software) · [Tap Issues](https://github.com/SELFEMO/homebrew-tap/issues)
