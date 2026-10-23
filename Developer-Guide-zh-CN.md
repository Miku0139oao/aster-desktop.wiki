# 🛠️ 开发与构建指南（简体中文）

> 🌐 **语言切换 / Language**：[[🇹🇼 繁體中文|Developer-Guide]] ｜ **🇨🇳 简体中文** ｜ [[🇺🇸 English|Developer-Guide-en]]

## 1. 开发环境要求

开始构建前，请确认本地环境符合 `toolchain.json` 与项目要求：
* **Flutter SDK**：建议 `^3.13.5` 或更高版本
* **Go Toolchain**：`1.26.3`（用于编译 `bridge/` 模块）
* **平台原生编译工具**：
  * **Windows**：Visual Studio (MSVC / C++ 桌面开发工作负载) + CMake
  * **macOS**：Xcode + CocoaPods
  * **Linux**：GCC / Clang + CMake + GTK3 开发头文件

---

## 2. 常用开发与编译命令

```bash
# 1. 克隆仓库并安装 Flutter 依赖包
git clone https://github.com/Miku0139oao/aster-desktop.git
cd aster-desktop
flutter pub get

# 2. 编译 Go Bridge 核心桥接程序
cd bridge
go mod download
go build -o ../aster-bridge ./cmd/aster-bridge
cd ..

# 3. 本地开发运行 (按平台选择 windows / macos / linux)
flutter run -d windows

# 4. 运行静态分析与单元测试
flutter analyze
flutter test

# 5. 构建正式版 Release
flutter build windows --release
```

如需制作各平台安装包，请参考仓库内的 `packaging/` 与 `scripts/` 目录脚本。
