# 📦 Aster Desktop 官方项目 Wiki（简体中文）

> 🌐 **语言切换 / Language**：[[🇹🇼 繁體中文|Home]] ｜ **🇨🇳 简体中文** ｜ [[🇺🇸 English|Home-en]]
> 🖥️ **交互式网页版 Wiki (GitHub Pages)**：[点此打开 Aster Desktop 交互式知识库](https://miku0139oao.github.io/aster-desktop/?lang=zh-Hans)

欢迎来到 **Aster Desktop** (`Miku0139oao/aster-desktop`) 官方项目 Wiki！
**Aster Desktop** 是一款基于 **Material 3** 设计语言打造的跨平台桌面代理客户端，底层由 `aster-core` 与 Go 语言编写的 `aster-bridge` 提供核心代理能力，前端使用 Flutter 构建现代化桌面界面，全面支持 **Windows、macOS 与 Linux**。

---

## 🌟 核心功能亮点

| 功能模块 | 说明 |
| :--- | :--- |
| **📡 订阅与节点管理** | 支持导入与定期更新远程订阅链接，内置 `yaml` 解析与 `re_editor` 编辑器，提供灵活的节点选择与连接策略 |
| **⚡ 一键快速连接** | 直观的连接切换开关，通过 WebSocket / Named Pipes 实时显示连接状态、上下行速率与流量统计 |
| **🛡️ 双重代理模式** | 支持轻量级 **系统代理 (System Proxy)** 与底层 **TUN 虚拟网卡模式** |
| **🔀 应用程序分流 (App Routing)** | 针对特定桌面应用程序自定义分流与代理规则（指定代理、直连或阻断） |
| **📈 流量统计与诊断 (Diagnostics)** | 提供实时流量图表、详细的 `logrus` 连接日志与系统网络诊断工具 |
| **🗔 系统托盘与窗口管理** | 支持系统托盘后台常驻、最小化至托盘、单实例防重复打开 (`window_manager` & `tray_manager`) |

---

## 🧭 Wiki 快速导航（简体中文）

1. [[🚀 快速开始与安装指南|Installation-and-Quickstart-zh-CN]]
2. [[🏗️ 系统架构与技术栈解析|Architecture-and-Tech-Stack-zh-CN]]
3. [[🛠️ 开发者构建与贡献指南|Developer-Guide-zh-CN]]

---

## 📜 开源许可
本项目采用 [GNU General Public License v3.0 (GPL-3.0)](https://github.com/Miku0139oao/aster-desktop/blob/main/LICENSE) 许可发布。
