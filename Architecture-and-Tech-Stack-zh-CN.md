# 🏗️ 系统架构与技术栈（简体中文）

> 🌐 **语言切换 / Language**：[[🇹🇼 繁體中文|Architecture-and-Tech-Stack]] ｜ **🇨🇳 简体中文** ｜ [[🇺🇸 English|Architecture-and-Tech-Stack-en]]

## 1. 双层核心架构

**Aster Desktop** 采用前后端解耦的桌面双层架构：
* **前端应用层 (Flutter / Dart 54.5%)**：基于 Material 3 设计规范，负责桌面 UI、状态管理、YAML 编辑器 (`re_editor`)、窗口控制 (`window_manager`) 与系统托盘 (`tray_manager`)。
* **后端桥接层 (Go 32.8%)**：位于 `bridge/` 目录下的 `aster-bridge`，集成 `github.com/Miku0139oao/aster-core` 核心引擎，通过 Windows 命名管道 (`go-winio`) 与 WebSocket (`coder/websocket`) 与前端实时通信。

---

## 2. 目录结构总览

```text
aster-desktop/
├── .github/workflows/   # GitHub Actions CI/CD 自动化构建与发布工作流
├── assets/              # 应用程序资源文件（aster.png, aster.ico 等）
├── bridge/              # Go 语言核心桥接模块（介于 Flutter 前端与 aster-core 之间）
│   ├── cmd/aster-bridge/# 桥接程序入口点 (Main)
│   ├── internal/desktop/# 桌面端系统交互与控制逻辑
│   ├── go.mod           # Go 模块定义文件 (Go 1.26.3)
│   └── go.sum           # Go 模块校验文件
├── docs/                # 项目文档与界面截图
├── evidence/            # 自动化测试与关闭请求验证凭据/日志
├── integration_test/    # Flutter 集成测试套件
├── lib/                 # Flutter/Dart 前端应用程序主要源代码
├── linux/               # Linux 平台原生 Runner 与 CMake 构建配置
├── macos/               # macOS 平台原生 Runner 与 Swift/Xcode 配置
├── packaging/           # 各平台安装包构建脚本与打包规格
├── scripts/             # 辅助脚本（文档发布、编译与离线文档生成）
├── test/                # 单元测试与 Widget 测试
├── test_driver/         # 集成测试驱动脚本
├── windows/             # Windows 平台原生 Runner 与 C++/CMake 配置
├── pubspec.yaml         # Flutter / Dart 依赖包定义与资源配置文件
└── toolchain.json       # 工具链与构建环境规格定义
```

---

## 3. 主要依赖库

### 前端 (`pubspec.yaml` · Dart SDK `^3.13.5`)
* `window_manager: ^0.5.2` — 桌面窗口控制
* `tray_manager: 0.5.3` — 系统托盘图标与菜单管理
* `re_editor: 0.10.0` — 代码与配置文件编辑器组件
* `yaml: ^3.1.3` — YAML 解析
* `file_selector: ^1.1.0` / `path_provider: ^2.1.6` / `url_launcher: ^6.3.2`

### 后端 (`bridge/go.mod` · Go `1.26.3`)
* `github.com/Miku0139oao/aster-core` — 核心代理引擎库
* `github.com/Microsoft/go-winio v0.6.2` — Windows Named Pipes 通信
* `github.com/coder/websocket v1.8.12` — WebSocket 实时流推送
* `github.com/sirupsen/logrus v1.9.4` — 结构化日志记录
* `golang.org/x/sys v0.30.0` / `gopkg.in/yaml.v3 v3.0.1`
