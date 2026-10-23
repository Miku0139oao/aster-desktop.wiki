# 🚀 Installation & Quickstart Guide (English)

> 🌐 **Language Switcher**：[[🇹🇼 繁體中文|Installation-and-Quickstart]] ｜ [[🇨🇳 简体中文|Installation-and-Quickstart-zh-CN]] ｜ **🇺🇸 English**

## 1. Download & Installation

Visit the official [GitHub Releases](https://github.com/Miku0139oao/aster-desktop/releases) page and download the prebuilt package for your operating system:

* **🪟 Windows**: Download the `.exe` installer or portable archive. (Run as Administrator when using **TUN Mode**.)
* **🍎 macOS**: Download the `.dmg` disk image or `.app` bundle and drag **Aster Desktop.app** into `/Applications`.
* **🐧 Linux**: Download the Linux package and ensure GTK3 and system tray libraries (e.g., `libayatana-appindicator`) are installed. Grant `CAP_NET_ADMIN` or root privileges for TUN Mode.

---

## 2. First Connection in 4 Steps

1. **Launch Aster Desktop**: Start the application and verify that the `aster-bridge` backend service is connected.
2. **Import Subscriptions**: Navigate to the **Subscriptions** tab, paste your subscription URL, or edit YAML proxy profiles directly using the built-in `re_editor`.
3. **Select Node & Proxy Mode**:
   * **System Proxy**: Best for everyday web browsing and apps that respect OS proxy settings.
   * **TUN Mode**: Layer-3 virtual network interface capturing all system TCP/UDP traffic (ideal for games and CLI tools).
   * **App Routing**: Define per-application rules (Proxy vs. Direct).
4. **Connect & Monitor**: Toggle the main connection switch to inspect real-time throughput and structured logs in **Diagnostics**.
