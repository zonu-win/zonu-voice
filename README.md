<div align="center">

<img src=".github/assets/icon-512.png" alt="Zonu Voice Icon" width="96" height="96" />

# Zonu Voice

**Multi-script Bangla, Hindi & English keyboard, OS/on-device voice typing, resizable Floating Overlays, Same Wi-Fi Phone-to-PC dictation & Direct Mic (`Ctrl+Alt+D`) live wireless PC microphone â€” 100% free forever.**

[![Version](https://img.shields.io/badge/Version-v0.1.0-059669?style=for-the-badge)](https://github.com/zonu-win/zonu-voice/releases)
[![Downloads](https://img.shields.io/github/downloads/zonu-win/zonu-voice/total?style=for-the-badge&color=0ea5e9&label=Downloads)](https://github.com/zonu-win/zonu-voice/releases)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android-0284c7?style=for-the-badge)](https://voice.zonu.win/download)
[![License](https://img.shields.io/badge/License-100%25%20Freeware-16a34a?style=for-the-badge)](./LICENSE)
[![Engine](https://img.shields.io/badge/Built%20With-Rust%20%2B%20Tauri%20v2-ea580c?style=for-the-badge&logo=rust&logoColor=white)](./docs/ARCHITECTURE.md)
[![Privacy](https://img.shields.io/badge/Telemetry-Zero%20Tracking-7c3aed?style=for-the-badge)](./SECURITY.md)

[What Is Zonu Voice?](#what-is-zonu-voice) Â· [Use Cases](#what-can-you-use-zonu-voice-for) Â· [Downloads](#cross-platform-downloads--availability) Â· [Screenshots](#interface--screenshots) Â· [Why Zonu Voice?](#why-zonu-voice) Â· [Architecture](#how-it-works) Â· [Quick Start](#quick-start-3-steps) Â· [FAQ](#frequently-asked-questions) Â· [Discussions](https://github.com/zonu-win/zonu-voice/discussions) Â· [Official Website](https://voice.zonu.win/)

<br />

<img src=".github/assets/banner.png" alt="Zonu Voice â€” Multi-Script Keyboard, Voice Typing & Same Wi-Fi Companion by Zonu.Win" width="100%" />

</div>

---

> [!NOTE]
> **Official Distribution Repository:** This repository hosts official **Zonu Voice** compiled releases, full documentation, SHA-256 verification checksums, and community issue tracking only. **Zonu Voice** is **100% Freeware** â€” free forever for personal, educational, studio, and commercial use, with **zero ads, zero telemetry, and zero keystroke logging**. Source code is closed and not distributed here.

---

## What Is Zonu Voice?

**Zonu Voice** is a lightweight, privacy-first **multi-script keyboard, voice dictation suite, and Same Wi-Fi Phone-to-PC microphone companion** built with **Rust** and **Tauri v2** by **Zonu.Win (Zonu Organisation)**. Instead of juggling separate typing tools, cloud dictation subscriptions, and third-party phone-mic utilities, Zonu Voice combines everything into one fast, native, zero-telemetry desktop and mobile suite.

Type naturally across **6 built-in layouts** (**English**, **Bangla Classic**, **Bangla Unicode**, **Bangla Phonetic**, **Hindi Classic**, and **Hindi Phonetic**) using either **Physical** hardware remapping or a **Virtual** touch grid with context-aware conjuncts, vowel signs, next-word suggestions, double-tap Shift-Lock, and a fixed-height Number Pad. Dictate hands-free with **Auto-Stop Mic Timer**, detach an **8-direction resizable Floating Virtual Keyboard** or slim **Only Voice** pill above any app, or pair your **Android phone over Same Wi-Fi** via QR code â€” either to dictate live text into your PC cursor (`Ctrl+Alt+M`) or to stream your phone strictly as a **Direct Mic (`Ctrl+Alt+D`)** live wireless microphone into PC voice apps (**ChatGPT Voice**, **Discord**, **Zoom**, **Meet**, **OBS**) via a virtual audio cable with **Auto-Stop on Silence (`1â€“600s`)**, **Background Noise Filter** (`Quiet Room / Normal / Noisy Room`), and zero cloud relay.

Designed as a true **cross-platform ecosystem** for **Windows 10/11 (`x64`)**, **macOS Universal (Apple Silicon & Intel)**, **Linux (`x64` â€” `.deb`, `.rpm`, `.AppImage`)**, and **Android 10+ Universal (`.apk`)**, Zonu Voice also includes a zero-install **Mobile Web Companion** served straight from your PC over local Wi-Fi.

### One Lightweight App Replacing Four Tools

| If you are looking for a free alternative toâ€¦ | What Zonu Voice gives you instead |
| --- | --- |
| **Paid Bangla / Hindi Typing Suites** | 6 built-in Physical & Virtual layouts for English, Bangla, and Hindi with smart conjunct hints, Shift-Lock, and system-wide physical remapping â€” **100% free forever**. |
| **Windows On-Screen Keyboard (OSK)** | An **8-direction resizable Floating Virtual Keyboard** with emoji, symbols, fixed-height Number Pad, clipboard history, text-editing pad, and System Tray docking. |
| **Cloud Voice Dictation Subscriptions** | Live Bangla, Hindi & English dictation via your device OS/browser speech engine (plus **Android 12+ on-device offline fallback**) with **Auto-Stop Mic Timer** (`2sâ€“30s` or custom `1â€“300s`) and **0 bytes** sent to Zonu servers. |
| **WO Mic / Cloud Phone-Mic Bridges** | Built-in **Same Wi-Fi Connect** LAN bridge with instant QR code pairing, embedded **Mobile Web Companion**, remote voice typing (`Ctrl+Alt+M`), and **Direct Mic (`Ctrl+Alt+D`)** virtual audio streaming with adaptive silence auto-stop over your local router. |

---

## What Can You Use Zonu Voice For?

| Real-World Use Case | How Zonu Voice Helps |
| --- | --- |
| **Bangla & Hindi Writers / Journalists**<br /><sub>Fast Multi-Script Drafting</sub> | Switch seamlessly between **Bangla Classic**, **Bangla Unicode**, **Bangla Phonetic**, **Hindi Classic**, **Hindi Phonetic**, and **English** with `Ctrl+Alt+L` in any desktop app. |
| **PC Users Without a Desktop Microphone**<br /><sub>Phone-to-PC Voice & Direct Mic</sub> | Scan the PC QR code from your Android phone on the same Wi-Fi router: dictate straight into Word/Docs/browsers (`Ctrl+Alt+M`) or stream live phone mic audio into ChatGPT Voice, Discord, Zoom & OBS via **Direct Mic** (`Ctrl+Alt+D`) with adaptive silence auto-stop. |
| **Hands-Free Dictation & Note-Taking**<br /><sub>Only Voice Floating Pill</sub> | Collapse the app into a slim floating mic capsule with 5-second auto-hiding controls, **Continuous Voice Listening**, and **Auto-Stop Mic Timer** so the mic never stays open unintentionally. |
| **Touchscreens, Tablets & Accessibility**<br /><sub>Floating Virtual Keyboard</sub> | Detach a resizable on-screen keyboard with **Double-Tap Shift-Lock**, fixed-height Number Pad, cursor arrow pad, and clipboard history while the main app stays minimized in the System Tray. |
| **Students, Offices & Shared Workstations**<br /><sub>Zero-Install Portable & MSI</sub> | Run the **Standalone Portable `.exe`** from any USB drive or deploy the native **`.msi`**, **`.dmg`**, **`.deb`**, or **`.rpm`** across labs and offices with zero accounts or telemetry. |
| **Android Daily Typing & Dictation**<br /><sub>Dedicated Android IME</sub> | Use Zonu Voice as your Android system keyboard with compact Bangla/Hindi/English grids and a long-press **Curved 3-Action Voice Arc** (Close, Backspace, Expand). |

> Explore step-by-step workflows for every scenario in [`docs/USE_CASES.md`](./docs/USE_CASES.md).

---

## Cross-Platform Downloads & Availability

Choose either official source to download unmodified, SHA-256 verified releases:

- **Option 1 â€” [Official Website Download Portal](https://voice.zonu.win/download):** Global edge downloads with an interactive local browser SHA-256 verifier (0 bytes uploaded).
- **Option 2 â€” [GitHub Releases](https://github.com/zonu-win/zonu-voice/releases):** Direct release binaries and [`SHA256SUMS.txt`](./SHA256SUMS.txt) hosted on GitHub.

### Supported Platforms

| Platform | Status | Formats | Details |
| --- | :---: | --- | --- |
| **Windows 10/11 (`x64`)** | **Available (`v0.1.0`)** | Setup `.exe`, MSI `.msi`, Portable `.exe` | Native Rust + Tauri v2 desktop builds with System Tray & global hotkeys. |
| **macOS Universal** *(Apple Silicon & Intel)* | **Available (`v0.1.0`)** | Universal `.dmg` | Native WKWebView + Rust core for M1â€“M4 and Intel Macs. |
| **Linux (`x64`)** | **Available (`v0.1.0`)** | `.deb`, `.rpm`, `.AppImage` | Native packages for Ubuntu, Debian, Fedora, Arch, Manjaro & more. |
| **Android 10+** *(Universal)* | **Available (`v0.1.0`)** | Universal `.apk` | `arm64-v8a`, `armeabi-v7a` & `x86_64` â€” dedicated Android IME & Same Wi-Fi companion. |
| **Mobile Web Companion** *(Android & iOS)* | **Available Now** | Any Modern Browser | Hosted locally by the PC app over Same Wi-Fi â€” zero phone installation required. |

### Official `v0.1.0` Packages & SHA-256 Checksums

| Platform & Edition | GitHub Release | Website Mirror | Size | SHA-256 Checksum |
| --- | --- | :---: | --- | --- |
| **Windows Setup (`.exe`)** | [`Zonu-Voice-0.1.0-Windows-x64-Setup.exe`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-Windows-x64-Setup.exe) | [Website](https://voice.zonu.win/download) | 1.62 MB<br /><sub>1,700,807 bytes</sub> | `0DAAA4679042FC29C31130848C39955B94BEA37C0CD9046CB71E99646A729C28` |
| **Windows MSI (`.msi`)** | [`Zonu-Voice-0.1.0-Windows-x64.msi`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-Windows-x64.msi) | [Website](https://voice.zonu.win/download) | 2.09 MB<br /><sub>2,187,264 bytes</sub> | `D356B9E65FA1C916D0EF8B6E6E2CAFF95E0761726773D7B5E96D74B12EFD610F` |
| **Windows Portable (`.exe`)** | [`Zonu-Voice-0.1.0-Windows-x64-Portable.exe`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-Windows-x64-Portable.exe) | [Website](https://voice.zonu.win/download) | 3.47 MB<br /><sub>3,635,200 bytes</sub> | `DC07526514CEE3F26A21858A115F5E5240772C1F790178E9FD9055A7047AD9B0` |
| **macOS Universal (`.dmg`)** | [`Zonu-Voice-0.1.0-macOS-Universal.dmg`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-macOS-Universal.dmg) | [Website](https://voice.zonu.win/download) | 3.99 MB<br /><sub>4,187,799 bytes</sub> | `3FA4948D2D45F8D97305C982A83DCBE6FEEF2565AD8802300F9E6D565547A2DE` |
| **Linux Debian / Ubuntu (`.deb`)** | [`Zonu-Voice-0.1.0-Linux-x64.deb`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-Linux-x64.deb) | [Website](https://voice.zonu.win/download) | 2.18 MB<br /><sub>2,285,650 bytes</sub> | `5CF5EB87D2A6EE1199195EA9F7F16FCE98A8DC56776B29126E044B2368E8F6E8` |
| **Linux Fedora / RHEL (`.rpm`)** | [`Zonu-Voice-0.1.0-Linux-x64.rpm`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-Linux-x64.rpm) | [Website](https://voice.zonu.win/download) | 2.18 MB<br /><sub>2,290,618 bytes</sub> | `7B0AB98F1A3B760BC835E3663AAF6D671D0B822722176DE55B3400C888A7BBEF` |
| **Linux Portable (`.AppImage`)** | [`Zonu-Voice-0.1.0-Linux-x64.AppImage`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-Linux-x64.AppImage) | [Website](https://voice.zonu.win/download) | 77.25 MB<br /><sub>81,005,048 bytes</sub> | `37503443F124A1510792E4D7A09D4AD9A4299BE1F4694B1F2E9418A4C059B73F` |
| **Android Universal (`.apk`)** | [`Zonu-Voice-0.1.0-Android.apk`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-Android.apk) | [Website](https://voice.zonu.win/download) | 14.19 MB<br /><sub>14,884,743 bytes</sub> | `0EFAE361CAB1C7E17E36738D30BCF89A013B9ACDF66BBD80D057CB7C0D41B169` |

<details>
<summary><b>Verify Binary Integrity (Windows, macOS &amp; Linux SHA-256 Check)</b></summary>

<br />

Compare the hash output against [`SHA256SUMS.txt`](./SHA256SUMS.txt) or the [Official Release Manifest](https://voice.zonu.win/version.json):

```powershell
# Windows (PowerShell)
Get-FileHash .\Zonu-Voice-0.1.0-Windows-x64-Setup.exe -Algorithm SHA256
Get-FileHash .\Zonu-Voice-0.1.0-Windows-x64.msi -Algorithm SHA256
Get-FileHash .\Zonu-Voice-0.1.0-Windows-x64-Portable.exe -Algorithm SHA256
```

```bash
# macOS
shasum -a 256 Zonu-Voice-0.1.0-macOS-Universal.dmg

# Linux / Android APK
sha256sum Zonu-Voice-0.1.0-Linux-x64.deb Zonu-Voice-0.1.0-Linux-x64.rpm Zonu-Voice-0.1.0-Linux-x64.AppImage Zonu-Voice-0.1.0-Android.apk
```

Or drag and drop any downloaded file into the zero-upload local WebCrypto verifier on the [Official Download Page](https://voice.zonu.win/download).

</details>

---

## Interface & Screenshots

Explore the real **Zonu Voice v0.1.0** desktop, Floating Overlay, Same Wi-Fi Connect & Android Companion interface â€” click any image to zoom, or open the [full 8-screen walkthrough (`docs/SCREENSHOTS.md`)](./docs/SCREENSHOTS.md).

### Voice & Keyboard â€” Light & Dark Mode

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/01-voice-and-keyboard-light.png" alt="Voice & Keyboard â€” Light Mode" /><br />
      <sub><b>Light Mode</b> â€” Multi-script Physical/Virtual keyboard, live suggestions strip, <code>Phone QR</code>, <code>Voice Type</code>, and System Tray controls.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/02-voice-and-keyboard-dark.png" alt="Voice & Keyboard â€” Dark Mode & Compact Sidebar" /><br />
      <sub><b>Dark Mode &amp; Compact Sidebar</b> â€” High-contrast low-glare theme with collapsible icon-only navigation rail and full dark keyboard.</sub>
    </td>
  </tr>
</table>

### Only Voice Pill & Same Wi-Fi Phone-to-PC Bridge

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/03-only-voice-floating-mode.png" alt="Only Voice Floating Mode" /><br />
      <sub><b>Only Voice Floating Mode</b> â€” Slim draggable voice pill with 5-second auto-hiding controls, <code>BN-1</code> Bangla Classic live transcript &amp; <code>Float Only Voice</code>.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/04-same-wifi-connect-lan.png" alt="Same Wi-Fi Connect â€” LAN Bridge & QR Pairing" /><br />
      <sub><b>Same Wi-Fi Connect (LAN Only)</b> â€” Local Rust HTTP/JSON bridge, pairing code, QR code, zero-install Mobile Web Companion URL &amp; 3-step guide.</sub>
    </td>
  </tr>
</table>

### Android Companion & Floating Virtual Keyboard

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/05-android-companion-preview.png" alt="Android Companion & Standalone IME Preview" /><br />
      <sub><b>Android Companion &amp; IME Preview</b> â€” Touch-compact mobile keyboard, live suggestions, integrated mic &amp; <code>Switch Mode</code> between IME and PC link.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/06-floating-keyboard-overlay.png" alt="Floating Virtual Keyboard Overlay" /><br />
      <sub><b>Floating Virtual Keyboard</b> â€” Detachable 8-direction resizable desktop keyboard that floats above any app while the main window minimizes.</sub>
    </td>
  </tr>
</table>

### Engine Settings & About / Runtime Specs

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/07-engine-settings-layouts.png" alt="Engine Settings â€” Keyboard & Language Layouts" /><br />
      <sub><b>Engine Settings</b> â€” 6 clean sub-tabs covering Default &amp; Permissions, 6 Bangla/Hindi/English layouts, Voice &amp; Mic Timer, Direct Mic (Auto-Stop &amp; Noise Filter), System &amp; Wi-Fi, and 7 Global Shortcuts.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/08-about-updates-and-specs.png" alt="About, Updates & Runtime Specifications" /><br />
      <sub><b>About, Updates &amp; Specs</b> â€” Built-in User Guide, Privacy &amp; License viewer, live Rust + Tauri v2 runtime diagnostics, SHA-256 verified support &amp; feedback composer.</sub>
    </td>
  </tr>
</table>

<p align="center"><a href="./docs/SCREENSHOTS.md"><b>View Full 8-Screen Walkthrough &amp; Option Descriptions â†’</b></a></p>

---

## Why Zonu Voice?

| Capability | **Zonu Voice** | Paid Typing Suites | OS Built-In OSK / Dictation | Cloud Phone-Mic Apps |
| --- | :---: | :---: | :---: | :---: |
| **Bangla + Hindi + English (6 Layouts)** | Yes (Physical & Virtual) | Usually 1 language | Limited layouts | No |
| **8-Direction Resizable Floating Keyboard** | Yes (with Tray docking) | Rare | Basic fixed OSK | No |
| **Slim Only Voice Floating Pill** | Yes (5s auto-hide) | No | Basic bar | No |
| **Same Wi-Fi Phone-to-PC Voice Typing** | Yes (QR + Web Companion) | No | No | Often cloud/drivers |
| **Direct Mic (`Ctrl+Alt+D` â€” Live Phone Mic for ChatGPT / Discord / Zoom)** | Yes (LAN PCM + Virtual Cable, 0 typing) | No | No | Paid / Ads / Cloud |
| **Adaptive Silence Auto-Stop & Noise Filter** | Yes (`1â€“600s`, Quiet/Normal/Noisy) | No | No | Rare |
| **Auto-Stop Mic Timer (`1â€“300s`)** | Yes (Settings + Toolbar) | No | No | Rare |
| **Cross-Platform (Win / Mac / Linux / Android)** | Yes (`v0.1.0` live) | Mostly Windows only | OS-locked | Partial |
| **Zero Telemetry & Zero Keystroke Logging** | Yes | Varies | OS telemetry | Often ad-supported |
| **Cost** | **$0 Forever (Freeware)** | Paid / Trial | OS-bundled | Freemium / Ads |

---

## Complete Feature Overview (All 9 Modules)

| Module | What It Does |
| --- | --- |
| **1. Voice & Keyboard Workspace** | Primary multi-script editor with 6 Physical & Virtual layouts (**English**, **Bangla Classic**, **Bangla Unicode**, **Bangla Phonetic**, **Hindi Classic**, **Hindi Phonetic**), context-aware conjuncts, localized next-word suggestions, double-tap **Shift-Lock**, fixed-height Number Pad, emoji/symbols, clipboard history, and text-editing cursor pad. |
| **2. Only Voice Floating Pill** | Ultra-slim floating microphone capsule on desktop (5-second auto-hiding controls + one-click System Tray button) and mobile long-press **Curved 3-Action Voice Arc** (**Close**, **Backspace**, **Expand**). |
| **3. Same Wi-Fi Connect (LAN Bridge)** | Embedded Rust `std::net` local HTTP/JSON + PCM server (port `47821`) with instant QR code pairing, zero-install **Mobile Web Companion** for Android & iOS browsers, and remote voice typing (`Ctrl+Alt+M`) directly into any PC cursor with zero cloud relay. |
| **4. Direct Mic â€” Phone â†’ PC Live Virtual Microphone (`Ctrl+Alt+D`)** | Turns your paired phone into a pure wireless PC microphone with **zero on-screen typing** â€” streams live 16 kHz mono PCM audio over local Wi-Fi straight into a virtual audio cable (**VB-Audio Virtual Cable** on Windows, **BlackHole** on macOS, **PipeWire/PulseAudio** on Linux) for **ChatGPT Voice**, **Discord**, **Zoom**, **Meet**, and **OBS**. Includes **Auto-Stop on Silence (`1â€“600s`)** and **Adaptive Background Noise Filter** (`Quiet Room` / `Normal` / `Noisy Room`) to save phone battery even while minimized to the System Tray. |
| **5. Android Companion & IME** | Native Android 10+ Universal app & system IME with touch-compact Bangla/Hindi/English grids, 2-step IME setup wizard, Android 12+ on-device offline speech fallback, and low-power mobile engine. |
| **6. Floating Virtual Keyboard** | Detachable, 8-direction resizable desktop keyboard overlay with **Minimize App & Keep Keyboard** so you can type into any external application while the main dashboard stays in the System Tray. |
| **7. Sub-Tabbed Engine Settings** | 6 organized tabs covering **Default & Permissions**, **Keyboard & Layouts**, **Voice & Mic Timer** (Continuous Listening, Mic Sound, Auto-Stop Timer), **Direct Mic** (Auto-Stop on Silence `1â€“600s` & adaptive Background Noise Filter: Quiet Room / Normal / Noisy Room), **System & Wi-Fi** (Day/Dark theme, Autostart, Tray, LAN Lock), and **7 Global Desktop Shortcuts**. |
| **8. Built-In About & Offline Guide** | Embedded offline User Guide, Privacy Policy, Freeware License terms, live Rust + Tauri v2 runtime diagnostics, SHA-256 verified voluntary donation details, and release update checker. |
| **9. Security & Privacy Core** | Zero keystroke logging, zero analytics SDKs, zero Zonu cloud servers, RAM-only Direct Mic PCM ring buffer (~350 ms, zero disk recording, 100% local Rust RMS VAD), Win32 `ShellExecuteW` safe URL launching, per-user single-instance mutex, and SHA-256 verified multi-platform releases. |

---

## How It Works

```mermaid
flowchart LR
  subgraph PC["Your Desktop PC (Windows / macOS / Linux)"]
    K["Physical & Virtual\n6-Layout Engine"]
    R["Rust Core\n(Hook + Injector + LAN Server)"]
    OV["Floating Keyboard &\nOnly Voice Pill"]
    LAN["Local Wi-Fi Bridge\n(HTTP/JSON + PCM Port 47821)"]
    DM["Direct Mic Bridge\n(Virtual Cable + Local RMS VAD)"]
  end

  PH["Android App / IME\nor Mobile Web Browser"]
  OS["OS / On-Device\nSpeech Engine"]
  APP["Any Active App\n(Word, Browser, Chat, IDE)"]
  VAPP["PC Voice Apps\n(ChatGPT Voice, Discord, Zoom, OBS)"]

  K --> R
  OV --> R
  R --> APP
  PH <-->|"Same Wi-Fi LAN Only\n(QR Pairing Â· 0 Cloud)"| LAN
  LAN <-->|"Voice Typing (Ctrl+Alt+M)"| R
  LAN -->|"Direct Mic PCM (Ctrl+Alt+D)"| DM
  DM -->|"Live Audio Â· 0 Typing"| VAPP
  PH -. "Dictation" .-> OS
  R -. "Desktop Dictation" .-> OS
```

> Deep dive into the Rust native hook, Tauri v2 shell, Same Wi-Fi LAN bridge, and privacy matrix in [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md).

---

## Quick Start (3 Steps)

### Type in Bangla, Hindi & English on Desktop
1. Launch **Zonu Voice** and choose your active layouts under **Engine Settings â†’ Keyboard & Layouts**.
2. Minimize to the **System Tray** (`Ctrl+Alt+T`) or detach the **Floating Keyboard** (`Ctrl+Alt+F`).
3. Press `Ctrl+Alt+L` inside any app to cycle layouts, or `Ctrl+Alt+M` to start/stop voice typing.

### Use Your Android Phone as a Wireless PC Microphone
1. Connect your PC and phone to the **same local Wi-Fi router**.
2. Open **Same Wi-Fi Connect** on your PC to display the local QR code and pairing code.
3. Scan the QR code with the **Zonu Voice Android app** (or open the **Mobile Web Companion** URL in any mobile browser). Press `Ctrl+Alt+M` to dictate directly into your PC cursor, or press `Ctrl+Alt+D` for **Direct Mic** (streams phone audio into VB-Audio Virtual Cable / BlackHole / PipeWire for ChatGPT Voice, Discord, Zoom & OBS with zero typing).

### Set Up Zonu Voice Keyboard on Android
1. Install `Zonu-Voice-0.1.0-Android.apk` and open **Engine Settings â†’ Default & Permissions**.
2. Tap **Enable Zonu Voice IME** and **Select as Default Keyboard**.
3. Type across any app, or **long-press the Mic key** for the slim **Curved 3-Action Voice Arc**.

---

## Global Desktop Shortcuts

All 7 global desktop shortcuts work system-wide (including while minimized to the **System Tray**) and can be customized anytime in **Engine Settings â†’ Keyboard Shortcuts**:

| Shortcut (Default) | Action |
| --- | --- |
| `Ctrl+Alt+L` | **Switch Language / Layout** â€” Cycle through your enabled keyboard layouts |
| `Ctrl+Alt+M` | **Toggle Microphone** â€” Start or stop voice typing (triggers paired phone mic if connected) |
| `Ctrl+Alt+D` | **Direct Mic (Phone â†’ PC Apps)** â€” Stream paired phone audio into virtual mic for ChatGPT Voice, Discord, Zoom & OBS without typing |
| `Ctrl+Alt+V` | **Only Voice Floating Bar** â€” Toggle the compact floating voice pill |
| `Ctrl+Alt+K` | **Open Virtual Keyboard** â€” Restore the app and open the virtual on-screen keyboard |
| `Ctrl+Alt+F` | **Toggle Floating Keyboard** â€” Detach or restore the resizable desktop floating keyboard |
| `Ctrl+Alt+T` | **Minimize to System Tray** â€” Hide the window to the tray while keeping shortcuts active |

---

## System Requirements & Technical Specs

| Specification | Details |
| --- | --- |
| **Target Platforms** | Windows 10/11 `x64`, macOS Universal (`arm64` + `x86_64`), Linux `x64`, and Android 10+ Universal (`v0.1.0` live) |
| **Web Companion Compatibility** | Android & iOS (any modern mobile browser over Same Wi-Fi, zero install) |
| **Core Stack** | Rust (`std::net`, Win32 native hook & injector) + Tauri v2 + React + TypeScript + Tailwind CSS 4 |
| **Build Optimization** | Native binary (`opt-level = "z"`, full LTO, `codegen-units = 1`, stripped symbols) |
| **Keyboard Engine** | 6 Physical & Virtual layouts (English, Bangla Classic/Unicode/Phonetic, Hindi Classic/Phonetic) |
| **Speech Recognition** | OS/Browser Speech API on Desktop + Android `SpeechRecognizer` (Android 12+ on-device offline fallback) |
| **Same Wi-Fi LAN Bridge** | Private embedded Rust HTTP/JSON + PCM server (default port `47821`) + QR pairing |
| **Direct Mic Audio Bridge** | 16 kHz mono PCM over local LAN â†’ Virtual Audio Cable (VB-Cable / BlackHole / PipeWire), ~350 ms volatile RAM ring buffer (0 recording), 100% local Rust adaptive RMS VAD (`1â€“600s` auto-stop, Quiet/Normal/Noisy) |
| **Cloud Storage Required** | None (0 bytes uploaded to Zonu.Win servers) |
| **Telemetry / Analytics** | None (0 tracking requests; lightweight `/version.json` update manifest check only) |
| **Publisher** | Zonu.Win (Zonu Organisation) |

---

## Platform Roadmap

| Platform | Status | Formats |
| --- | :---: | --- |
| **Windows 10/11 (`x64`)** | **Available (`v0.1.0`)** | Setup `.exe`, MSI `.msi`, Portable `.exe` |
| **macOS Universal (`arm64` + `x86_64`)** | **Available (`v0.1.0`)** | Universal `.dmg` |
| **Linux (`x64`)** | **Available (`v0.1.0`)** | `.deb`, `.rpm`, `.AppImage` |
| **Android 10+ (`Universal`)** | **Available (`v0.1.0`)** | Universal `.apk` (`arm64-v8a`, `armeabi-v7a`, `x86_64`) |
| **Mobile Web Companion** | **Available Now** | Any modern Android/iOS browser (Same Wi-Fi) |
| **Bundled Desktop Offline Speech** | **Planned** | Optional local Whisper / Vosk desktop speech models |

---

## Frequently Asked Questions

<details>
<summary><b>Is Zonu Voice free? Is it open source?</b></summary>

Yes, **100% Freeware** â€” free forever for personal, educational, studio, and commercial use with zero ads, zero paywalls, and zero subscriptions. The software is **closed-source**; this repository publishes official compiled releases, documentation, checksums, and issue tracking only.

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
<summary><b>How does Direct Mic (Ctrl+Alt+D) work for ChatGPT Voice, Discord, or Zoom?</b></summary>

Press `Ctrl+Alt+D` (or click **Direct Mic** in **Same Wi-Fi Connect** or the System Tray) to stream live 16 kHz phone microphone audio over local Wi-Fi straight into a virtual audio cable (**VB-Audio Virtual Cable** on Windows, **BlackHole** on macOS, **PipeWire/PulseAudio** on Linux) â€” zero on-screen typing, zero cloud relay, zero recording. Configure **Auto-Stop on Silence (`1â€“600s`)** and **Background Noise Filter** (`Quiet Room` / `Normal` / `Noisy Room`) in **Engine Settings â†’ Direct Mic** so streaming stops automatically when silent to save phone battery.

</details>

<details>
<summary><b>Does Zonu Voice log keystrokes or collect personal data?</b></summary>

Strictly never. Zonu Voice has zero keystroke logging, zero analytics SDKs, zero tracking cookies, and zero Zonu cloud servers. Preferences and clipboard history stay strictly on your device.

</details>

<details>
<summary><b>Where can I report a bug or security vulnerability?</b></summary>

For general bugs or feature ideas, open a [GitHub Issue](https://github.com/zonu-win/zonu-voice/issues) (see [`CONTRIBUTING.md`](./CONTRIBUTING.md)). For security vulnerabilities, please email **[info@zonu.win](mailto:info@zonu.win)** privately (see [`SECURITY.md`](./SECURITY.md)).

</details>

Read all 15 detailed Q&As in [`docs/FAQ.md`](./docs/FAQ.md).

---

## Documentation & Community Standards Hub

| Document | Description |
| --- | --- |
| [`docs/USE_CASES.md`](./docs/USE_CASES.md) | Step-by-step real-world workflows (multi-script typing, Phone-to-PC mic, Floating Overlays, Android IME) |
| [`docs/USER_GUIDE.md`](./docs/USER_GUIDE.md) | Complete 6-chapter reference & controls guide for Desktop and Android |
| [`docs/SCREENSHOTS.md`](./docs/SCREENSHOTS.md) | Full 8-screen visual walkthrough & option descriptions (Desktop & Mobile) |
| [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) | Rust native hook, Tauri v2 shell, Same Wi-Fi LAN bridge & privacy matrix |
| [`docs/FAQ.md`](./docs/FAQ.md) | 15 detailed answers on layouts, voice engines, Wi-Fi pairing, licensing & verification |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history and `v0.1.0` multi-platform highlights |
| [`SHA256SUMS.txt`](./SHA256SUMS.txt) | Official cryptographic checksums for all Windows, macOS, Linux & Android `v0.1.0` binaries |
| [`SECURITY.md`](./SECURITY.md) | Vulnerability reporting, privacy guarantees & SHA-256 verification policy |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Community guidelines for bug reports, feature requests & release verification |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | Contributor Covenant v2.1 community standards |
| [`LICENSE`](./LICENSE) | Zonu Voice Freeware License (100% Free Forever) |

---

<div align="center">

**Published by [Zonu.Win](https://voice.zonu.win/) (Zonu Organisation)**  
[Official Website](https://voice.zonu.win/) Â· [Download Page](https://voice.zonu.win/download) Â· [User Guide](https://voice.zonu.win/guide) Â· [Developer Portal](https://developer.lenbd.org/) Â· [Support Email](mailto:info@zonu.win)

<sub>Â© 2027 Zonu.Win (Zonu Organisation). All rights reserved.</sub>

</div>
