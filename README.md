<div align="center">

<img src=".github/assets/icon-512.png" alt="Zonu Voice Icon" width="96" height="96" />

# Zonu Voice

**Multi-script Bangla, Hindi & English keyboard, OS/on-device voice typing, resizable Floating Overlays & Same Wi-Fi Phone-to-PC microphone bridge — 100% free forever.**

[![Version](https://img.shields.io/badge/Version-v0.1.0-059669?style=for-the-badge)](https://github.com/zonu-win/zonu-voice/releases)
[![Downloads](https://img.shields.io/github/downloads/zonu-win/zonu-voice/total?style=for-the-badge&color=0ea5e9&label=Downloads)](https://github.com/zonu-win/zonu-voice/releases)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android-0284c7?style=for-the-badge)](https://voice.zonu.win/download)
[![License](https://img.shields.io/badge/License-100%25%20Freeware-16a34a?style=for-the-badge)](./LICENSE)
[![Engine](https://img.shields.io/badge/Built%20With-Rust%20%2B%20Tauri%20v2-ea580c?style=for-the-badge&logo=rust&logoColor=white)](./docs/ARCHITECTURE.md)
[![Privacy](https://img.shields.io/badge/Telemetry-Zero%20Tracking-7c3aed?style=for-the-badge)](./SECURITY.md)

[What Is Zonu Voice?](#what-is-zonu-voice) · [Use Cases](#what-can-you-use-zonu-voice-for) · [Downloads](#cross-platform-downloads--availability) · [Screenshots](#interface--screenshots) · [Install & Verify](#quick-install--integrity-verification) · [Shortcuts](#global-desktop-shortcuts) · [Architecture](#how-it-works) · [FAQ](#frequently-asked-questions) · [Discussions](https://github.com/zonu-win/zonu-voice/discussions) · [Official Website](https://voice.zonu.win/)

<br />

<img src=".github/assets/banner.png" alt="Zonu Voice — Multi-Script Keyboard, Voice Typing & Same Wi-Fi Companion by Zonu.Win" width="100%" />

</div>

---

> [!NOTE]
> **Official Distribution Repository:** This repository hosts official **Zonu Voice** compiled releases, full documentation, SHA-256 verification checksums, and community issue tracking only. **Zonu Voice** is **100% Freeware** — free forever for personal, academic, studio, and commercial use, with **zero ads, zero telemetry, and zero keystroke logging**. Source code is closed and not distributed here.

---

## What Is Zonu Voice?

**Zonu Voice** is a lightweight, privacy-first **multi-script keyboard, voice dictation suite, and Same Wi-Fi Phone-to-PC microphone companion** built with **Rust** and **Tauri v2** by **Zonu.Win (Zonu Organisation)**. Instead of juggling separate typing tools, cloud dictation subscriptions, and third-party phone-mic utilities, Zonu Voice combines everything into one fast, native, zero-telemetry desktop and mobile suite.

Type naturally across **6 built-in layouts** (**English**, **Bangla Classic**, **Bangla Unicode**, **Bangla Phonetic**, **Hindi Classic**, and **Hindi Phonetic**) using either **Physical** hardware remapping or a **Virtual** touch grid with context-aware conjuncts, vowel signs, next-word suggestions, double-tap Shift-Lock, and a fixed-height Number Pad. Dictate hands-free with **Auto-Stop Mic Timer**, detach an **8-direction resizable Floating Virtual Keyboard** or slim **Only Voice** pill above any app, or pair your **Android phone over Same Wi-Fi** via QR code to stream live voice text straight into your PC cursor with zero cloud relay.

Designed as a true **cross-platform ecosystem** for **Windows 10/11 (`x64`)**, **macOS Universal (Apple Silicon & Intel)**, **Linux (`x64` — `.deb`, `.rpm`, `.AppImage`)**, and **Android 10+ Universal (`.apk`)**, Zonu Voice also includes a zero-install **Mobile Web Companion** served straight from your PC over local Wi-Fi.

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
| **Bangla & Hindi Writers / Journalists**<br /><sub>Fast Multi-Script Drafting</sub> | Switch seamlessly between **Bangla Classic**, **Bangla Unicode**, **Bangla Phonetic**, **Hindi Classic**, **Hindi Phonetic**, and **English** with `Ctrl+Alt+L` in any desktop app. |
| **PC Users Without a Desktop Microphone**<br /><sub>Phone-to-PC Same Wi-Fi Voice</sub> | Scan the PC QR code from your Android phone on the same Wi-Fi router (or open the Mobile Web Companion) and dictate straight into Word, Docs, WhatsApp Web, or browsers with zero cloud lag. |
| **Hands-Free Dictation & Note-Taking**<br /><sub>Only Voice Floating Pill</sub> | Collapse the app into a slim floating mic capsule with 5-second auto-hiding controls, **Continuous Voice Listening**, and **Auto-Stop Mic Timer** so the mic never stays open unintentionally. |
| **Touchscreens, Tablets & Accessibility**<br /><sub>Floating Virtual Keyboard</sub> | Detach a resizable on-screen keyboard with **Double-Tap Shift-Lock**, fixed-height Number Pad, cursor arrow pad, and clipboard history while the main app stays minimized in the System Tray. |
| **Android Daily Typing & Dictation**<br /><sub>Dedicated Android IME</sub> | Use Zonu Voice as your Android system keyboard with compact Bangla/Hindi/English grids and a long-press **Curved 3-Action Voice Arc** (Close, Backspace, Expand). |

> Explore step-by-step workflows for every scenario in [`docs/USE_CASES.md`](./docs/USE_CASES.md).

---

## Cross-Platform Downloads & Availability

Download official, unmodified releases from the [Official Download Page](https://voice.zonu.win/download) or [GitHub Releases](https://github.com/zonu-win/zonu-voice/releases).

### Supported Platforms

| Platform | Status | Formats | Details |
| --- | :---: | --- | --- |
| **Windows 10/11 (`x64`)** | **Available (`v0.1.0`)** | Setup `.exe`, MSI `.msi`, Portable `.exe` | Native Rust + Tauri v2 desktop builds with System Tray & global hotkeys. |
| **macOS Universal** *(Apple Silicon & Intel)* | **Available (`v0.1.0`)** | Universal `.dmg` | Native WKWebView + Rust core for M1–M4 and Intel Macs. |
| **Linux (`x64`)** | **Available (`v0.1.0`)** | `.deb`, `.rpm`, `.AppImage` | Native packages for Ubuntu, Debian, Fedora, Arch, Manjaro & more. |
| **Android 10+** *(Universal)* | **Available (`v0.1.0`)** | Universal `.apk` | `arm64-v8a`, `armeabi-v7a` & `x86_64` — dedicated Android IME & Same Wi-Fi companion. |
| **Mobile Web Companion** *(Android & iOS)* | **Available Now** | Any Modern Browser | Hosted locally by the PC app over Same Wi-Fi — zero phone installation required. |

### Official `v0.1.0` Packages & SHA-256 Checksums

| Platform & Edition | Filename | Size | SHA-256 Checksum |
| --- | --- | --- | --- |
| **Windows Setup (`.exe`)** | [`Zonu-Voice-0.1.0-Windows-x64-Setup.exe`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-Windows-x64-Setup.exe) | 1.62 MB<br /><sub>1,700,807 bytes</sub> | `0DAAA4679042FC29C31130848C39955B94BEA37C0CD9046CB71E99646A729C28` |
| **Windows MSI (`.msi`)** | [`Zonu-Voice-0.1.0-Windows-x64.msi`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-Windows-x64.msi) | 2.09 MB<br /><sub>2,187,264 bytes</sub> | `D356B9E65FA1C916D0EF8B6E6E2CAFF95E0761726773D7B5E96D74B12EFD610F` |
| **Windows Portable (`.exe`)** | [`Zonu-Voice-0.1.0-Windows-x64-Portable.exe`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-Windows-x64-Portable.exe) | 3.47 MB<br /><sub>3,635,200 bytes</sub> | `DC07526514CEE3F26A21858A115F5E5240772C1F790178E9FD9055A7047AD9B0` |
| **macOS Universal (`.dmg`)** | [`Zonu-Voice-0.1.0-macOS-Universal.dmg`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-macOS-Universal.dmg) | 3.99 MB<br /><sub>4,187,799 bytes</sub> | `3FA4948D2D45F8D97305C982A83DCBE6FEEF2565AD8802300F9E6D565547A2DE` |
| **Linux Debian / Ubuntu (`.deb`)** | [`Zonu-Voice-0.1.0-Linux-x64.deb`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-Linux-x64.deb) | 2.18 MB<br /><sub>2,285,650 bytes</sub> | `5CF5EB87D2A6EE1199195EA9F7F16FCE98A8DC56776B29126E044B2368E8F6E8` |
| **Linux Fedora / RHEL (`.rpm`)** | [`Zonu-Voice-0.1.0-Linux-x64.rpm`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-Linux-x64.rpm) | 2.18 MB<br /><sub>2,290,618 bytes</sub> | `7B0AB98F1A3B760BC835E3663AAF6D671D0B822722176DE55B3400C888A7BBEF` |
| **Linux Portable (`.AppImage`)** | [`Zonu-Voice-0.1.0-Linux-x64.AppImage`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-Linux-x64.AppImage) | 77.25 MB<br /><sub>81,005,048 bytes</sub> | `37503443F124A1510792E4D7A09D4AD9A4299BE1F4694B1F2E9418A4C059B73F` |
| **Android Universal (`.apk`)** | [`Zonu-Voice-0.1.0-Android.apk`](https://github.com/zonu-win/zonu-voice/releases/download/v0.1.0/Zonu-Voice-0.1.0-Android.apk) | 14.19 MB<br /><sub>14,884,743 bytes</sub> | `0EFAE361CAB1C7E17E36738D30BCF89A013B9ACDF66BBD80D057CB7C0D41B169` |
| **Checksums Manifest** | [`SHA256SUMS.txt`](./SHA256SUMS.txt) | 873 bytes | Official SHA-256 manifest for all 8 release packages |

---

## Quick Install & Integrity Verification

- **Windows:** Run `Zonu-Voice-0.1.0-Windows-x64-Setup.exe` (or `Zonu-Voice-0.1.0-Windows-x64.msi`), or launch `Zonu-Voice-0.1.0-Windows-x64-Portable.exe` directly with zero installation.
- **macOS:** Open `Zonu-Voice-0.1.0-macOS-Universal.dmg` and drag **Zonu Voice** into your **Applications** folder (supports Apple Silicon M1–M4 and Intel).
- **Linux:** Install via `sudo apt install ./Zonu-Voice-0.1.0-Linux-x64.deb` (Ubuntu/Debian), `sudo dnf install ./Zonu-Voice-0.1.0-Linux-x64.rpm` (Fedora/RHEL), or run `chmod +x Zonu-Voice-0.1.0-Linux-x64.AppImage && ./Zonu-Voice-0.1.0-Linux-x64.AppImage` on any x64 distro.
- **Android:** Install `Zonu-Voice-0.1.0-Android.apk` (Android 10+ Universal — signed with our permanent release keystore), then enable **Zonu Voice** under **System → Languages & Input**.

```powershell
# Windows (PowerShell)
Get-FileHash .\Zonu-Voice-0.1.0-Windows-x64-Setup.exe -Algorithm SHA256
```

```bash
# macOS
shasum -a 256 Zonu-Voice-0.1.0-macOS-Universal.dmg

# Linux
sha256sum -c SHA256SUMS.txt
```

> You can also drag-and-drop any downloaded package into the zero-upload local WebCrypto SHA-256 verifier on the [Official Download Page](https://voice.zonu.win/download) (0 bytes uploaded).

---

## Interface & Screenshots

Explore the real **Zonu Voice v0.1.0** desktop, Floating Overlay, Same Wi-Fi Connect & Android Companion interface — click any image to zoom, or open the [full 8-screen walkthrough (`docs/SCREENSHOTS.md`)](./docs/SCREENSHOTS.md).

### Voice & Keyboard — Light & Dark Mode

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/01-voice-and-keyboard-light.png" alt="Voice & Keyboard — Light Mode" /><br />
      <sub><b>Light Mode</b> — Multi-script Physical/Virtual keyboard, live suggestions strip, <code>Phone QR</code>, <code>Voice Type</code>, and System Tray controls.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/02-voice-and-keyboard-dark.png" alt="Voice & Keyboard — Dark Mode & Compact Sidebar" /><br />
      <sub><b>Dark Mode &amp; Compact Sidebar</b> — High-contrast low-glare theme with collapsible icon-only navigation rail and full dark keyboard.</sub>
    </td>
  </tr>
</table>

### Only Voice Pill & Same Wi-Fi Phone-to-PC Bridge

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/03-only-voice-floating-mode.png" alt="Only Voice Floating Mode" /><br />
      <sub><b>Only Voice Floating Mode</b> — Slim draggable voice pill with 5-second auto-hiding controls, <code>BN-1</code> Bangla Classic live transcript &amp; <code>Float Only Voice</code>.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/04-same-wifi-connect-lan.png" alt="Same Wi-Fi Connect — LAN Bridge & QR Pairing" /><br />
      <sub><b>Same Wi-Fi Connect (LAN Only)</b> — Local Rust HTTP/JSON bridge, pairing code, QR code, zero-install Mobile Web Companion URL &amp; 3-step guide.</sub>
    </td>
  </tr>
</table>

### Android Companion & Floating Virtual Keyboard

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/05-android-companion-preview.png" alt="Android Companion & Standalone IME Preview" /><br />
      <sub><b>Android Companion &amp; IME Preview</b> — Touch-compact mobile keyboard, live suggestions, integrated mic &amp; <code>Switch Mode</code> between IME and PC link.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/06-floating-keyboard-overlay.png" alt="Floating Virtual Keyboard Overlay" /><br />
      <sub><b>Floating Virtual Keyboard</b> — Detachable 8-direction resizable desktop keyboard that floats above any app while the main window minimizes.</sub>
    </td>
  </tr>
</table>

### Engine Settings & About / Runtime Specs

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/07-engine-settings-layouts.png" alt="Engine Settings — Keyboard & Language Layouts" /><br />
      <sub><b>Engine Settings</b> — 5 clean sub-tabs covering Default &amp; Permissions, 6 Bangla/Hindi/English layouts, Voice &amp; Mic Timer, System &amp; Wi-Fi, and 6 Global Shortcuts.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/08-about-updates-and-specs.png" alt="About, Updates & Runtime Specifications" /><br />
      <sub><b>About, Updates &amp; Specs</b> — Built-in User Guide, Privacy &amp; License viewer, live Rust + Tauri v2 runtime diagnostics, SHA-256 verified support &amp; feedback composer.</sub>
    </td>
  </tr>
</table>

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
| **Speech Recognition** | OS/Browser Speech API on Desktop + Android `SpeechRecognizer` (Android 12+ on-device offline fallback; bundled Whisper/Vosk planned) |
| **Same Wi-Fi LAN Bridge** | Private local Rust HTTP/JSON server (default port `47821`) + QR pairing + embedded Mobile Web Companion |
| **Cloud Storage Required** | None (0 bytes uploaded to Zonu.Win servers) |
| **Telemetry / Analytics** | None (0 tracking requests; lightweight `/version.json` update check only) |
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

For general bugs or feature ideas, open a [GitHub Issue](https://github.com/zonu-win/zonu-voice/issues) (see [`CONTRIBUTING.md`](./CONTRIBUTING.md)). For security vulnerabilities, please email **[info@zonu.win](mailto:info@zonu.win)** privately (see [`SECURITY.md`](./SECURITY.md)).

</details>

Read all 15 detailed Q&As in [`docs/FAQ.md`](./docs/FAQ.md).

---

## Documentation & Community Standards Hub

| Document | Description |
| --- | --- |
| [`docs/USE_CASES.md`](./docs/USE_CASES.md) | Step-by-step real-world workflows (multi-script typing, Phone-to-PC mic, Floating Overlays, Android IME) |
| [`docs/USER_GUIDE.md`](./docs/USER_GUIDE.md) | Complete 6-chapter reference & controls guide for Desktop and Android |
| [`docs/SCREENSHOTS.md`](./docs/SCREENSHOTS.md) | Visual walkthrough showcase (Desktop & Mobile interfaces) |
| [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) | Rust native hook, Tauri v2 shell, Same Wi-Fi LAN bridge & privacy layers |
| [`docs/FAQ.md`](./docs/FAQ.md) | 15 detailed answers on layouts, voice engines, Wi-Fi pairing, licensing & verification |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history and `v0.1.0` multi-platform highlights |
| [`SHA256SUMS.txt`](./SHA256SUMS.txt) | Official cryptographic checksums for all Windows, macOS, Linux & Android binaries |
| [`SECURITY.md`](./SECURITY.md) | Vulnerability reporting, privacy guarantees & SHA-256 verification policy |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Community guidelines for bug reports, feature requests & release verification |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | Contributor Covenant v2.1 community standards |
| [`LICENSE`](./LICENSE) | Zonu Voice Freeware License (100% Free Forever) |

---

<div align="center">

**Published by [Zonu.Win](https://voice.zonu.win/) (Zonu Organisation)**  
[Official Website](https://voice.zonu.win/) · [Download Page](https://voice.zonu.win/download) · [User Guide](https://voice.zonu.win/guide) · [Developer Portal](https://developer.lenbd.org/) · [Support Email](mailto:info@zonu.win)

<sub>© 2026 Zonu.Win (Zonu Organisation). All rights reserved.</sub>

</div>
