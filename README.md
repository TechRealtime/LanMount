# LanMount — Mount Android Storage as a Native Windows Drive (`Z:\`)

**LanMount** by **KitBold Digital** turns your Android phone's internal storage, SD card, and external USB OTG drives into a native Windows drive letter over encrypted local **Wi-Fi**, **USB (ADB / AOA)**, or **Turbo Dual-Link**—with zero cloud uploads and zero file-size limits.

Official Product Page: **https://digital.kitbold.com/products/lanmount-wireless-usb-drive-bridge-app**

---

## Direct Downloads (v2.0.0)

| Platform | File | Size | Direct Download |
|---|---|---:|---|
| **Windows 10 / 11 (64-bit)** | `LanMountSetup-v2.0.0-x64.exe` | 143.6 MB | [Download Windows Installer](https://github.com/TechRealtime/LanMount/releases/download/v2.0.0/LanMountSetup-v2.0.0-x64.exe) |
| **Android (6.0+ / API 23+)** | `LanMount-v2.0.0.apk` *(Free Forever)* | 11.5 MB | [Download Android APK](https://github.com/TechRealtime/LanMount/releases/download/v2.0.0/LanMount-v2.0.0.apk) |

> Checksums are published in each release's `checksums.sha256`.

---

## Key Capabilities

- **True Windows Drive Letters (`Z:\`–`D:\`) via Dokan VFS:** Mount as a Network Mapped Drive or Local Disk directly in File Explorer.
- **USB + Wi-Fi Turbo Dual-Link & Auto Failover:** Combine Wi-Fi and USB bandwidth simultaneously, or unplug USB mid-transfer and stay mounted over Wi-Fi.
- **ADB + AOA USB Mode:** Works over USB Debugging (ADB) or automatically falls back to Android Open Accessory (AOA) bulk USB—no Developer Options required.
- **Zero-Lag SSD Read-Ahead Cache:** Configurable `512 MB – 5 GB` isolated per-device read-ahead cache + adjacent photo prefetch (`prev/next`) eliminates Explorer freezes.
- **Instant Two-Way Sharing:** Windows right-click *Send to -> LanMount Phone* and Android Gallery/WhatsApp Share Target straight into your PC's `LanMount Shared` Quick Access folder.
- **100% Local Security:** TLS 1.3 + SHA-256 fingerprint pinning, PBKDF2-HMAC-SHA256 auth, Windows DPAPI credential vault, and optional standard RFC-959 FTP mode.

---

## Quick Start

1. Install **LanMountSetup-v2.0.0-x64.exe** on Windows (automatically bundles `.NET 10`, Dokan, and UsbDk drivers).
2. Install **LanMount-v2.0.0.apk** on Android, grant Storage / All Files permission, and tap **Start Server**.
3. Connect over Wi-Fi LAN or plug in a USB cable, choose a drive letter (`Auto Z:`), and click **Mount Drive**.
4. **Windows Pro Trial & Licensing:** New accounts include a **30-Day Full Pro Trial** on sign-in, then transition to **Free Basic** (1 Wi-Fi phone, 1 volume). Android stays 100% free.

---

*Developed by KitBold Digital • https://digital.kitbold.com/*
