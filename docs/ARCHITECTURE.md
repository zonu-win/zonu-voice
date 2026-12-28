# Zonu Voice — System Architecture & Security Blueprint

**Zonu Voice** is engineered as a lightweight, zero-Electron, local-first multi-platform application using **Rust**, **Tauri v2**, **React**, **TypeScript**, and **Tailwind CSS 4**.

---

## 4-Stage Input & Voice Signal Pipeline

```text
[1. Input Capture]               [2. Rust & Speech Core]            [3. Tauri v2 Native Shell]        [4. Instant Text Output]
- Physical Keyboard Hook  --->   - Multi-Script Mapper       --->   - WebView2 / Android WebView  --> - Unicode Bangla/Hindi/EN
- Virtual Touch Grid             - Context Conjunct Engine          - 8-Edge Floating Keyboard        - Active OS Cursor / Editor
- PC / Phone Microphone          - Auto-Stop Mic Timer              - 5s Auto-Hide Only Voice Pill    - Zero Cloud Storage
- Same Wi-Fi LAN Packet          - std::net LAN HTTP/JSON           - System Tray & 6 Global Hotkeys  - Zero Telemetry
```

---

## Core Engine Modules

| Module | Layer | Responsibility |
| --- | --- | --- |
| **Multi-Script Layout Engine** | Rust + TypeScript | Physical & Virtual layouts for English, Bangla (Classic, Unicode, Phonetic), and Hindi (Classic, Phonetic). |
| **System Keyboard Hook & Injector** | Rust (Win32) | Low-level Windows physical key interception, global shortcut detection, and Unicode `SendInput` text injection. |
| **Context-Aware Conjunct & Suggestion Core** | Rust + TypeScript | Dynamic vowel signs, conjunct hints, and offline localized next-word predictions. |
| **OS & On-Device Speech Bridge** | WebSpeech / Android | Connects to OS/browser speech recognition and Android 12+ on-device offline speech packs (Whisper/Vosk planned). |
| **Same Wi-Fi LAN Bridge** | Rust (`std::net`) | Lightweight local HTTP/JSON server (port `47821`) with QR handshake, embedded Mobile Web Companion, and bidirectional mic control. |
| **Window, Tray & Single-Instance Core** | Rust + Tauri v2 | Per-user Win32 named mutex + loopback wake socket, zero-flash autostart, per-mode window position memory, and System Tray menu. |
| **External Link & Integrity Guard** | Rust (Win32 + SHA-256) | Safe `ShellExecuteW` URL launching on Windows and runtime SHA-256 verification for official Zonu.Win donation destinations. |

---

## Data Flow & Privacy Matrix

| Feature / Component | Processing Location | Network Usage | Stored by Zonu |
| --- | --- | --- | --- |
| **Multi-Script Keyboard & Suggestions** | 100% On-Device | None (Offline) | None (`0 bytes`) |
| **Android 12+ On-Device Speech Fallback** | On-Device (Android 12+) | None when offline pack installed | None (`0 bytes`) |
| **OS / Browser Speech Recognition** | Device OS / Browser API | OS speech provider only (never Zonu) | None (`0 bytes`) |
| **Same Wi-Fi Phone-to-PC Bridge** | Private Local Wi-Fi LAN | Local router HTTP/JSON only | None (`0 bytes`) |
| **Engine Settings & Shortcuts** | Local Device Storage | None | None (`0 bytes`) |
| **Manual Update Check** | User-triggered only | `GET https://voice.zonu.win/version.json` | None (`0 bytes`) |
| **Website SHA-256 Verifier** | Browser WebCrypto RAM | `0 bytes` uploaded | None (`0 bytes`) |

---

## Build & Performance Profile

- **Release Cargo Profile:** `opt-level = "z"`, `lto = true`, `codegen-units = 1`, `panic = "abort"`, `strip = true`.
- **Memory Discipline:** Trims working set when minimized to the Windows System Tray and constrains WebView2 heap headroom so background footprint stays minimal.
- **No Electron Overhead:** Uses native Windows WebView2 and Android WebView, keeping standalone binaries compact (~3.5 MB on Windows x64).
