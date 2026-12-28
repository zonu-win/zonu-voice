<div align="center">

<img src=".github/assets/icon-512.png" alt="Zonu Voice Icon" width="96" height="96" />

# Zonu Voice

**Multi-script Bangla, Hindi & English keyboard, OS/on-device voice typing, resizable Floating Overlays & Same Wi-Fi Phone-to-PC mic bridge — 100% free forever.**

[![Version](https://img.shields.io/badge/Version-v0.1.0-059669?style=for-the-badge)](https://github.com/zonu-win/zonu-voice/releases)
[![Downloads](https://img.shields.io/github/downloads/zonu-win/zonu-voice/total?style=for-the-badge&color=0ea5e9&label=Downloads)](https://github.com/zonu-win/zonu-voice/releases)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20Android%20%7C%20macOS*%20%7C%20Linux*-0284c7?style=for-the-badge)](https://voice.zonu.win/download)
[![License](https://img.shields.io/badge/License-100%25%20Freeware-16a34a?style=for-the-badge)](./LICENSE)
[![Engine](https://img.shields.io/badge/Built%20With-Rust%20%2B%20Tauri%20v2-ea580c?style=for-the-badge&logo=rust&logoColor=white)](./docs/ARCHITECTURE.md)
[![Privacy](https://img.shields.io/badge/Telemetry-Zero%20Tracking-7c3aed?style=for-the-badge)](./SECURITY.md)

[What Is Zonu Voice?](#what-is-zonu-voice) · [Use Cases](#what-can-you-use-zonu-voice-for) · [Downloads](#cross-platform-downloads--availability) · [Screenshots](#interface--screenshots) · [Shortcuts](#global-desktop-shortcuts) · [Architecture](#how-it-works) · [FAQ](#frequently-asked-questions) · [Discussions](https://github.com/zonu-win/zonu-voice/discussions) · [Official Website](https://voice.zonu.win/)

<br />

<img src=".github/assets/banner.png" alt="Zonu Voice — Multi-Script Keyboard, Voice Typing & Same Wi-Fi Companion by Zonu.Win" width="100%" />

</div>

---

> [!NOTE]
> **Official Distribution Repository:** This repository hosts official **Zonu Voice** compiled releases, full documentation, SHA-256 verification checksums, and issue tracking only. **Zonu Voice** is **100% Freeware** — free forever for personal, academic, studio, and commercial use, with **zero ads, zero telemetry, and zero keystroke logging**. Source code is closed and not distributed here.

---

## What Is Zonu Voice?

**Zonu Voice** is a lightweight, privacy-first **multi-script keyboard, voice dictation suite, and Same Wi-Fi Phone-to-PC microphone companion** built with **Rust** and **Tauri v2** by **Zonu.Win (Zonu Organisation)**. Instead of juggling separate typing tools, cloud dictation subscriptions, and third-party phone-mic apps, Zonu Voice brings everything together into one fast, native, zero-telemetry desktop and Android suite.

Type naturally across **6 built-in layouts** (**English**, **Bangla Classic**, **Bangla Unicode**, **Bangla Phonetic**, **Hindi Classic**, and **Hindi Phonetic**) using either **Physical** hardware remapping or a **Virtual** touch grid with context-aware conjuncts, vowel signs, next-word suggestions, double-tap Shift-Lock, and a fixed-height Number Pad. Dictate hands-free with **Auto-Stop Mic Timer**, detach an **8-direction resizable Floating Virtual Keyboard** or slim **Only Voice** pill above any app, or pair your **Android phone over Same Wi-Fi** via QR code to stream live voice text straight into your PC cursor with zero cloud relay.

### One Lightweight App Replacing Four Tools

| If you are looking for a free alternative to… | What Zonu Voice gives you instead |
| --- | --- |
| **Paid Bangla / Hindi Typing Suites** | 6 built-in Physical & Virtual layouts for English, Bangla, and Hindi with smart conjunct hints, Shift-Lock, and system-wide physical remapping — **100% free forever**. |
| **Windows On-Screen Keyboard (OSK)** | An **8-direction resizable Floating Virtual Keyboard** with emoji, symbols, fixed-height Number Pad, clipboard history, text-editing pad, and System Tray docking. |
| **Cloud Voice Dictation Subscriptions** | Live Bangla, Hindi & English dictation via your device OS/browser speech engine (plus **Android 12+ on-device offline fallback**) with **Auto-Stop Mic Timer** (`2s–30s` or custom `1–300s`) and **0 bytes** sent to Zonu servers. |
| **WO Mic / Cloud Phone-Mic Bridges** | Built-in **Same Wi-Fi Connect** LAN bridge with instant QR code pairing, embedded **Mobile Web Companion**, and bidirectional PC-to-phone mic control over your local router. |

---

## What Can You Use Zonu Voice For?

| Real-World Use Case | How Zonu Voice Helps |
| --- | --- |
| **Bangla & Hindi Writers / Journalists**<br /><sub>Fast Multi-Script Drafting</sub> | Switch seamlessly between **Bangla Classic**, **Bangla Unicode**, **Bangla Phonetic**, **Hindi Classic**, **Hindi Phonetic**, and **English** with `Ctrl+Alt+L` in any Windows app. |
| **PC Users Without a Desktop Microphone**<br /><sub>Phone-to-PC Same Wi-Fi Voice</sub> | Scan the PC QR code from your Android phone on the same Wi-Fi router and dictate straight into Word, Docs, WhatsApp Web, or browsers with zero cloud lag. |
| **Hands-Free Dictation & Note-Taking**<br /><sub>Only Voice Floating Pill</sub> | Collapse the app into a slim floating mic capsule with 5-second auto-hiding controls, **Continuous Voice Listening**, and **Auto-Stop Mic Timer** so the mic never stays open unintentionally. |
| **Touchscreens, Tablets & Accessibility**<br /><sub>Floating Virtual Keyboard</sub> | Detach a resizable on-screen keyboard with **Double-Tap Shift-Lock**, fixed-height Number Pad, cursor arrow pad, and clipboard history while the main app stays minimized. |
| **Android Daily Typing & Dictation**<br /><sub>Dedicated Android IME</sub> | Use Zonu Voice as your Android system keyboard with compact Bangla/Hindi/English grids and a long-press **Curved 3-Action Voice Arc** (Close, Backspace, Expand). |

See detailed workflows in [`docs/USE_CASES.md`](./docs/USE_CASES.md).

---

## Cross-Platform Downloads & Availability

| Platform | Package | Target | Status |
| --- | --- | --- | :---: |
| **Windows 10/11 (`x64`)** | `zonu-voice-setup.exe` | NSIS Setup Installer | Preparing (`v0.1.0`) |
| **Windows 10/11 (`x64`)** | `zonu-voice.msi` | Enterprise MSI Installer | Preparing (`v0.1.0`) |
| **Windows 10/11 (`x64`)** | `zonu-voice-standalone.exe` | Portable Standalone EXE | Preparing (`v0.1.0`) |
| **Android 10+** | `Zonu-Voice-0.1.0-Android.apk` | Universal (`arm64-v8a`, `armeabi-v7a`, `x86_64`) | Preparing (`v0.1.0`) |
| **macOS** | Universal `.dmg` | Apple Silicon & Intel | Planned |
| **Linux (`x64`)** | `.AppImage` / `.deb` / `.rpm` | Ubuntu, Debian, Fedora, Arch | Planned |

> Always verify downloaded binaries using [`SHA256SUMS.txt`](./SHA256SUMS.txt) or the zero-upload local browser SHA-256 verifier at [https://voice.zonu.win/download](https://voice.zonu.win/download).

---

## Interface & Screenshots

> **Screenshots Coming Shortly:** Official Desktop (Light/Dark), Floating Keyboard, Only Voice Pill, Same Wi-Fi Connect QR, Engine Settings, and Android IME screenshots will be added to [`.github/assets/screenshots/`](./.github/assets/screenshots/) and showcased in [`docs/SCREENSHOTS.md`](./docs/SCREENSHOTS.md).

---

## Global Desktop Shortcuts

All 6 global desktop shortcuts work system-wide (including while minimized to the **Windows System Tray**) and can be customized anytime in **Engine Settings → Keyboard Shortcuts**:

| Shortcut (Default) | Action |
| --- | --- |
| `Ctrl+Alt+L` | **Switch Language / Layout** — Cycle through your enabled keyboard layouts |
| `Ctrl+Alt+M` | **Toggle Microphone** — Start or stop voice typing (triggers paired phone mic if connected) |
| `Ctrl+Alt+V` | **Only Voice Floating Bar** — Toggle the compact floating voice pill |
| `Ctrl+Alt+K` | **Open Virtual Keyboard** — Restore the app and open the virtual on-screen keyboard |
| `Ctrl+Alt+F` | **Toggle Floating Keyboard** — Detach or restore the resizable desktop floating keyboard |
| `Ctrl+Alt+T` | **Minimize to System Tray** — Hide the window to the tray while keeping shortcuts active |

---

## How It Works

| Specification | Detail |
| --- | --- |
| **Core Stack** | Rust (`std::net`, Win32 native hook & injector) + Tauri v2 + React + TypeScript + Tailwind CSS 4 |
| **Build Optimization** | Native binary (`opt-level = "z"`, full LTO, `codegen-units = 1`, stripped symbols) |
| **Keyboard Engine** | 6 Physical & Virtual layouts (English, Bangla Classic/Unicode/Phonetic, Hindi Classic/Phonetic) |
| **Speech Recognition** | OS/Browser Speech API on Desktop + Android `SpeechRecognizer` (Android 12+ on-device offline fallback; Whisper/Vosk planned) |
| **Same Wi-Fi LAN Bridge** | Private local Rust HTTP/JSON server (default port `47821`) + QR pairing + embedded Mobile Web Companion |
| **Cloud Storage Required** | None (0 bytes uploaded to Zonu.Win servers) |
| **Telemetry / Analytics** | None (0 tracking requests, manual-only `/version.json` update check) |
| **Publisher** | Zonu.Win (Zonu Organisation) |

Read the full technical blueprint in [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md).

---

## Frequently Asked Questions

<details>
<summary><b>Is Zonu Voice free? Is it open source?</b></summary>

Yes, **100% Freeware** — free forever for personal, academic, studio, and commercial use with zero ads, zero paywalls, and zero subscriptions. The software is **closed-source**; this repository publishes official compiled releases, documentation, checksums, and issue tracking only.

</details>

<details>
<summary><b>Does Zonu Voice work offline without internet?</b></summary>

All 6 keyboard layouts, smart suggestions, Floating Keyboard, and Same Wi-Fi Phone-to-PC pairing work **100% offline**. For voice dictation, Android 12+ devices automatically use on-device offline speech recognition when supported; bundled desktop Whisper/Vosk offline models are planned for a future release.

</details>

<details>
<summary><b>How does Same Wi-Fi Phone-to-PC voice typing work?</b></summary>

Open **Same Wi-Fi Connect** on your PC to display a local Wi-Fi QR code. Scan it with the Zonu Voice Android app (or open the embedded Mobile Web Companion URL in any mobile browser) on the same Wi-Fi router. Clicking the mic on your PC in any mode remotely activates your phone mic and streams live text straight to your PC with zero cloud relay.

</details>

<details>
<summary><b>Does Zonu Voice log keystrokes or collect personal data?</b></summary>

Strictly never. Zonu Voice has zero keystroke logging, zero analytics SDKs, zero tracking cookies, and zero Zonu cloud servers. Preferences and clipboard history stay strictly on your device.

</details>

<details>
<summary><b>Where can I report a bug or security vulnerability?</b></summary>

For general bugs or feature ideas, open a [GitHub Issue](https://github.com/zonu-win/zonu-voice/issues). For security vulnerabilities, please email **[info@zonu.win](mailto:info@zonu.win)** privately (see [`SECURITY.md`](./SECURITY.md)).

</details>

Read all 15 detailed Q&As in [`docs/FAQ.md`](./docs/FAQ.md).

---

## Documentation Hub

| Document | Description |
| --- | --- |
| [`docs/USE_CASES.md`](./docs/USE_CASES.md) | Step-by-step real-world workflows (multi-script typing, Phone-to-PC mic, Floating Overlays, Android IME) |
| [`docs/USER_GUIDE.md`](./docs/USER_GUIDE.md) | Complete 6-chapter reference & controls guide for Desktop and Android |
| [`docs/SCREENSHOTS.md`](./docs/SCREENSHOTS.md) | Visual walkthrough showcase (ready for Desktop & Mobile screenshots) |
| [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) | Rust native hook, Tauri v2 shell, Same Wi-Fi LAN bridge & privacy layers |
| [`docs/FAQ.md`](./docs/FAQ.md) | 15 detailed answers on layouts, voice engines, Wi-Fi pairing, licensing & verification |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history and `v0.1.0` highlights |
| [`SECURITY.md`](./SECURITY.md) | Vulnerability reporting, privacy guarantees & SHA-256 verification policy |
| [`SHA256SUMS.txt`](./SHA256SUMS.txt) | Official cryptographic checksums for all Windows & Android binaries |
| [`LICENSE`](./LICENSE) | Zonu Voice Freeware License (100% Free Forever) |

---

<div align="center">

**Published by [Zonu.Win](https://voice.zonu.win/) (Zonu Organisation)**  
Support & Security: [info@zonu.win](mailto:info@zonu.win) · Developer Portal: [developer.lenbd.org](https://developer.lenbd.org/) · Official Web Guide: [https://voice.zonu.win/guide](https://voice.zonu.win/guide)

<sub>© 2026 Zonu.Win (Zonu Organisation). All rights reserved.</sub>

</div>
