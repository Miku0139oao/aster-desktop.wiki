# 🚀 快速开始与安装指南（简体中文）

> 🌐 **语言切换 / Language**：[[🇹🇼 繁體中文|Installation-and-Quickstart]] ｜ **🇨🇳 简体中文** ｜ [[🇺🇸 English|Installation-and-Quickstart-en]]

## 1. 下载与安装

请前往项目的 [GitHub Releases](https://github.com/Miku0139oao/aster-desktop/releases) 页面，根据您的操作系统下载对应的预编译安装包：

* **🪟 Windows**：下载 `.exe` 安装程序或免安装压缩包（如需使用 TUN 模式，建议以系统管理员身份运行）。
* **🍎 macOS**：下载 `.dmg` 镜像或 `.app` 套件并拖入 `/Applications`。
* **🐧 Linux**：下载对应发行版软件包，并确保系统具备 GTK3 与系统托盘支持（如 `libayatana-appindicator`）。

---

## 2. 首次连接四步骤

1. **启动应用程序**：打开 Aster Desktop，确认主界面与后台 `aster-bridge` 服务正常就绪。
2. **导入订阅配置**：进入“订阅 (Subscriptions)”页面，粘贴订阅链接导入节点，或使用内置 `re_editor` 手动编辑 YAML 节点配置。
3. **选择节点与代理模式**：
   * **系统代理 (System Proxy)**：适合日常浏览器与支持系统代理的桌面应用。
   * **TUN 模式**：适合全局接管、桌面游戏与命令行 (CLI) 工具。
   * **应用程序分流 (App Routing)**：可针对单个桌面程序指定代理或直连策略。
4. **开启连接**：点击主界面“连接”开关，即可实时监控上下行速率与流量图表。
