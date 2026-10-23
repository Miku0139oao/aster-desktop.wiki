# 🛠️ 開發與建置指南 (Developer & Build Guide)

> 🌐 **語言切換 / Language**：**🇹🇼 繁體中文** ｜ [[🇨🇳 简体中文|Developer-Guide-zh-CN]] ｜ [[🇺🇸 English|Developer-Guide-en]]

## 1. 開發環境需求

開始建置前，請確認環境符合 `toolchain.json` 與專案要求：
* **Flutter SDK**：建議 `^3.13.5` 或更新版本
* **Go Toolchain**：`1.26.3`（用於編譯 `bridge/` 模組）
* **平台原生編譯工具**：
  * **Windows**：Visual Studio (MSVC / C++ 桌面開發工作負載) + CMake
  * **macOS**：Xcode + CocoaPods
  * **Linux**：GCC / Clang + CMake + GTK3 開發標頭檔

---

## 2. 常用開發與編譯指令

```bash
# 1. 取得儲存庫與 Flutter 相依套件
git clone https://github.com/Miku0139oao/aster-desktop.git
cd aster-desktop
flutter pub get

# 2. 編譯 Go Bridge 核心橋接程式
cd bridge
go mod download
go build -o ../aster-bridge ./cmd/aster-bridge
cd ..

# 3. 本地開發執行 (依平台選擇 windows / macos / linux)
flutter run -d windows

# 4. 執行靜態分析與單元測試
flutter analyze
flutter test

# 5. 建置正式版 Release
flutter build windows --release
```

如需製作各平台安裝包，請參考儲存庫內的 `packaging/` 與 `scripts/` 目錄腳本。
