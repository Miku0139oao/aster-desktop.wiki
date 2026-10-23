# 📦 Aster Desktop 官方專案 Wiki

> 🌐 **語言切換 / Language**：**🇹🇼 繁體中文** ｜ [[🇨🇳 简体中文|Home-zh-CN]] ｜ [[🇺🇸 English|Home-en]]
> 🖥️ **互動式網頁版 Wiki (GitHub Pages)**：[點此開啟 Aster Desktop 互動式知識庫](https://miku0139oao.github.io/aster-desktop/)

歡迎來到 **Aster Desktop** (`Miku0139oao/aster-desktop`) 官方專案 Wiki！
**Aster Desktop** 是一款基於 **Material 3** 設計語言打造的跨平台桌面代理客戶端，底層由 `aster-core` 與 Go 語言編寫的 `aster-bridge` 提供核心代理能力，前端使用 Flutter 構建現代化桌面介面，全面支援 **Windows、macOS 與 Linux**。

---

## 🌟 核心功能亮點

| 功能模組 | 說明 |
| :--- | :--- |
| **📡 訂閱與節點管理** | 支援匯入與定期更新遠端訂閱連結，內建 `yaml` 解析與 `re_editor` 編輯器，提供靈活的節點選擇與連接策略 |
| **⚡ 一鍵快速連線** | 直觀的連線切換開關，透過 WebSocket / Named Pipes 即時顯示連線狀態、上下行速率與流量統計 |
| **🛡️ 雙重代理模式** | 支援輕量級 **系統代理 (System Proxy)** 與底層 **TUN 虛擬網卡模式** |
| **🔀 應用程式分流 (App Routing)** | 針對特定桌面應用程式自訂分流與代理規則（指定代理、直連或阻擋） |
| **📈 流量統計與診斷 (Diagnostics)** | 提供即時流量圖表、詳細的 `logrus` 連線日誌與系統網路診斷工具 |
| **🗔 系統托盤與視窗管理** | 支援系統托盤背景常駐、最小化至托盤、單一實例防重複開啟 (`window_manager` & `tray_manager`) |

---

## 🧭 Wiki 快速導覽（繁體中文）

1. [[🚀 快速開始與安裝指南|Installation-and-Quickstart]]
2. [[🏗️ 系統架構與技術棧解析|Architecture-and-Tech-Stack]]
3. [[🛠️ 開發者建置與貢獻指南|Developer-Guide]]

---

## 📜 開源授權
本專案採用 [GNU General Public License v3.0 (GPL-3.0)](https://github.com/Miku0139oao/aster-desktop/blob/main/LICENSE) 授權發布。
