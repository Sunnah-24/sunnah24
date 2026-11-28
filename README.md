<div align="center">

# ☪️ Sunnah 24

### **Prophetic 24-Hour Lifestyle & Habit Planner**

*100% offline-first • SHA-256 integrity-verified • Built for PWA & Android 16 (API 36)*

<br>

[![Live Web App](https://img.shields.io/badge/🌐_Live_PWA-Launch_App-0d9488?style=for-the-badge&labelColor=0f172a)](https://mkrweb.github.io/sunnah-24/)
[![Download APK](https://img.shields.io/github/v/release/MKRWeb/sunnah-24?style=for-the-badge&label=📱_Android_Release&color=d97706&labelColor=0f172a)](https://github.com/MKRWeb/sunnah-24/releases/latest)
[![Privacy Policy](https://img.shields.io/badge/🛡️_Privacy-Zero_Tracking-0284c7?style=for-the-badge&labelColor=0f172a)](https://mkrweb.github.io/sunnah-24/privacy.html)
[![License](https://img.shields.io/badge/⚖️_License-AGPLv3-64748b?style=for-the-badge&labelColor=0f172a)](#license)

</div>

---

> **Sunnah 24** harmonizes daily Prophetic rhythms with modern chronobiology in a private, zero-telemetry workspace—combining a **32-habit 24-hour cycle**, **primary Hadith proofs**, **haptic digital Tasbih**, **Masnoon Adhkar**, and a **cryptographically verified local vault**.

---

## ✨ Core Highlights

| Pillar | What You Get |
| :--- | :--- |
| **🕒 24-Hour Prophetic Cycle** | **32 core habits** organized across **7 daily phases**—from *Tahajjud & Fajr* to *Prophetic Sleep*, alongside *Tibb Nabawi Nutrition*, *Fitrah Hygiene*, and *Akhlaq*. |
| **📖 Hadith & Science** | Every habit pairs verified citations (*Sahih al-Bukhari*, *Sahih Muslim*, *Sunan*) with practical chronobiology and physiological insights. |
| **📿 Haptic Tasbih & Adhkar** | Dedicated counter for post-Salah Tasbihat, Istighfar, Salawat, and Hawqalah with persistent lifetime analytics and Masnoon Adhkar. |
| **🛡️ SHA-256 Local Vault** | Local-first storage protected by a **SHA-256 checksum digest chain**, complete with 1-click signed JSON backup and integrity verification. |
| **☁️ Cloud-Signed Android Builds** | Built with **Capacitor 8** targeting **Android 16 (API 36)**—automatically compiled, aligned, and signed (`.apk` & `.aab`) via GitHub Actions. |

---

## 🧩 Architecture

```text
sunnah-24/
├── astronomy.js            # Solar & daily phase timing engine
├── storage.js              # Offline persistence + SHA-256 checksum chain
├── ui.js                   # Interactive views, habit tracking & haptic Tasbih
└── data/
    ├── habits-duas-data.js # 32 habits, Hadith proofs, science notes & Adhkar
    ├── i18n-data.js        # Localization & UI strings
    └── locations-data.js   # Location presets & coordinates
    
