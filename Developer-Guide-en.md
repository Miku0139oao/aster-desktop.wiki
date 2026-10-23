# 🛠️ Developer & Build Guide (English)

> 🌐 **Language Switcher**：[[🇹🇼 繁體中文|Developer-Guide]] ｜ [[🇨🇳 简体中文|Developer-Guide-zh-CN]] ｜ **🇺🇸 English**

## 1. Prerequisites & Toolchain

Ensure your development machine matches `toolchain.json`:
* **Flutter & Dart SDK**: `^3.13.5` or newer
* **Go Toolchain**: `1.26.3` (required to build `bridge/`)
* **Platform Native Compilers**:
  * **Windows**: Visual Studio (Desktop development with C++ / MSVC) + CMake
  * **macOS**: Xcode + CocoaPods
  * **Linux**: GCC / Clang + CMake + GTK3 development headers

---

## 2. Common Build & Test Commands

```bash
# 1. Clone repository & fetch Flutter dependencies
git clone https://github.com/Miku0139oao/aster-desktop.git
cd aster-desktop
flutter pub get

# 2. Build Go Bridge executable (aster-bridge)
cd bridge
go mod download
go build -o ../aster-bridge ./cmd/aster-bridge
cd ..

# 3. Run in development mode (choose windows / macos / linux)
flutter run -d windows

# 4. Run static analysis & tests
flutter analyze
flutter test

# 5. Build production release
flutter build windows --release
```

Refer to `packaging/` and `scripts/` for platform installer creation.
