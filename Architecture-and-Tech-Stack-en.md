# 🏗️ System Architecture & Tech Stack (English)

> 🌐 **Language Switcher**：[[🇹🇼 繁體中文|Architecture-and-Tech-Stack]] ｜ [[🇨🇳 简体中文|Architecture-and-Tech-Stack-zh-CN]] ｜ **🇺🇸 English**

## 1. Dual-Layer Architecture

**Aster Desktop** uses a decoupled two-tier desktop architecture:
* **Frontend Presentation Layer (Flutter / Dart 54.5%)**: Built with Material 3, handling UI rendering, subscription forms, built-in YAML code editing (`re_editor`), window lifecycle (`window_manager`), and system tray menus (`tray_manager`).
* **Backend Bridge Layer (Go 32.8%)**: Located in `bridge/` (`aster-bridge`), wrapping `github.com/Miku0139oao/aster-core` and communicating with the Flutter frontend over Windows Named Pipes (`go-winio`) and WebSocket (`coder/websocket`).

---

## 2. Repository Directory Structure

```text
aster-desktop/
├── .github/workflows/   # GitHub Actions CI/CD build & release pipelines
├── assets/              # Application icons & static assets (aster.png, aster.ico)
├── bridge/              # Go core bridge module between Flutter UI and aster-core
│   ├── cmd/aster-bridge/# Main entry point for aster-bridge executable
│   ├── internal/desktop/# Desktop OS proxy, TUN, and IPC control logic
│   ├── go.mod           # Go module definition (Go 1.26.3)
│   └── go.sum           # Go module checksums
├── docs/                # Documentation & UI screenshots
├── evidence/            # Automated test logs & clean shutdown verification records
├── integration_test/    # End-to-end Flutter desktop integration tests
├── lib/                 # Primary Flutter/Dart frontend source code
├── linux/               # Linux native C++/GTK/CMake runner
├── macos/               # macOS native Swift/Xcode runner
├── packaging/           # Cross-platform installer packaging specifications
├── scripts/             # Build, packaging, and documentation helper scripts
├── test/                # Unit & widget test suites
├── test_driver/         # Integration test driver scripts
├── windows/             # Windows native Win32/C++/CMake runner
├── pubspec.yaml         # Flutter / Dart dependencies & asset declarations
└── toolchain.json       # Pinned SDK & compiler toolchain specifications
```

---

## 3. Core Dependencies

### Frontend (`pubspec.yaml` · Dart SDK `^3.13.5`)
* `window_manager: ^0.5.2` — Desktop window sizing, minimize, and close interception
* `tray_manager: 0.5.3` — System Tray / Menu Bar icon and context menu
* `re_editor: 0.10.0` — Embedded code and YAML configuration editor
* `yaml: ^3.1.3` — YAML subscription parser
* `file_selector: ^1.1.0` / `path_provider: ^2.1.6` / `url_launcher: ^6.3.2`

### Backend (`bridge/go.mod` · Go `1.26.3`)
* `github.com/Miku0139oao/aster-core` — Core proxy & routing engine
* `github.com/Microsoft/go-winio v0.6.2` — High-speed Windows Named Pipes IPC
* `github.com/coder/websocket v1.8.12` — Real-time WebSocket telemetry streaming
* `github.com/sirupsen/logrus v1.9.4` — Structured logging for Diagnostics
* `golang.org/x/sys v0.30.0` / `gopkg.in/yaml.v3 v3.0.1`
