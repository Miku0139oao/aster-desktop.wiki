# 🏗️ 系統架構與技術棧 (Architecture & Tech Stack)

> 🌐 **語言切換 / Language**：**🇹🇼 繁體中文** ｜ [[🇨🇳 简体中文|Architecture-and-Tech-Stack-zh-CN]] ｜ [[🇺🇸 English|Architecture-and-Tech-Stack-en]]

## 1. 雙層核心架構

**Aster Desktop** 採用前後端分離的桌面雙層架構：
* **前端應用層 (Flutter / Dart 54.5%)**：基於 Material 3 設計規範，負責桌面 UI、狀態管理、YAML 編輯器 (`re_editor`)、視窗控制 (`window_manager`) 與系統托盤 (`tray_manager`)。
* **後端橋接層 (Go 32.8%)**：位於 `bridge/` 目錄下的 `aster-bridge`，整合 `github.com/Miku0139oao/aster-core` 核心引擎，透過 Windows 具名管道 (`go-winio`) 與 WebSocket (`coder/websocket`) 與前端即時通訊。

---

## 2. 目錄結構總覽

```text
aster-desktop/
├── .github/workflows/   # GitHub Actions CI/CD 自動化建置與發布工作流
├── assets/              # 應用程式資源檔案（aster.png, aster.ico 等）
├── bridge/              # Go 語言核心橋接模組（介於 Flutter 前端與 aster-core 之間）
│   ├── cmd/aster-bridge/# 橋接程式入口點 (Main)
│   ├── internal/desktop/# 桌面端系統互動與控制邏輯
│   ├── go.mod           # Go 模組定義檔 (Go 1.26.3)
│   └── go.sum           # Go 模組校驗檔
├── docs/                # 專案文檔與介面截圖
├── evidence/            # 自動化測試與關閉請求驗證憑據/日誌
├── integration_test/    # Flutter 整合測試套件
├── lib/                 # Flutter/Dart 前端應用程式主要原始碼
├── linux/               # Linux 平台原生 Runner 與 CMake 建置設定
├── macos/               # macOS 平台原生 Runner 與 Swift/Xcode 設定
├── packaging/           # 各平台安裝包建置腳本與打包規格
├── scripts/             # 輔助腳本（文件發布、編譯與離線文檔生成）
├── test/                # 單元測試與 Widget 測試
├── test_driver/         # 整合測試驅動腳本
├── windows/             # Windows 平台原生 Runner 與 C++/CMake 設定
├── pubspec.yaml         # Flutter / Dart 套件定義與資源設定檔
└── toolchain.json       # 工具鏈與建置環境規格定義
```

---

## 3. 主要相依套件

### 前端 (`pubspec.yaml` · Dart SDK `^3.13.5`)
* `window_manager: ^0.5.2` — 桌面視窗控制
* `tray_manager: 0.5.3` — 系統托盤圖示與選單管理
* `re_editor: 0.10.0` — 程式碼與設定檔編輯器元件
* `yaml: ^3.1.3` — YAML 解析
* `file_selector: ^1.1.0` / `path_provider: ^2.1.6` / `url_launcher: ^6.3.2`

### 後端 (`bridge/go.mod` · Go `1.26.3`)
* `github.com/Miku0139oao/aster-core` — 核心代理邏輯庫
* `github.com/Microsoft/go-winio v0.6.2` — Windows Named Pipes 通訊
* `github.com/coder/websocket v1.8.12` — WebSocket 即時串流
* `github.com/sirupsen/logrus v1.9.4` — 結構化日誌記錄
* `golang.org/x/sys v0.30.0` / `gopkg.in/yaml.v3 v3.0.1`
