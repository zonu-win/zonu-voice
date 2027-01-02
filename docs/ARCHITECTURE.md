# Zonu Voice — System Architecture & Security Blueprint

**Zonu Voice** is engineered as a lightweight, zero-Electron, local-first multi-platform application using **Rust**, **Tauri v2**, **React**, **TypeScript**, and **Tailwind CSS 4**.

---

## 4-Stage Input & Voice Signal Pipeline

```mermaid
flowchart LR
  subgraph IN["1. Input Capture"]
    I1["Physical Keyboard Hook"]
    I2["Virtual Touch Grid"]
    I3["PC / Phone Microphone"]
    I4["Same Wi-Fi LAN Packet"]
  end

  subgraph CORE["2. Rust & Speech Core"]
    C1["Multi-Script Mapper (6 Layouts)"]
    C2["Context Conjunct & Suggestion Engine"]
    C3["Auto-Stop Mic Timer"]
    C4["std::net LAN HTTP/JSON Bridge"]
  end

  subgraph SHELL["3. Tauri v2 Native Shell"]
    S1["WebView2 / WKWebView / WebKitGTK / Android WebView"]
    S2["8-Edge Floating Keyboard & 5s Only Voice Pill"]
    S3["System Tray & 7 Global Hotkeys"]
  end

  subgraph OUT["4. Instant Text Output"]
    O1["Unicode Bangla / Hindi / English"]
    O2["Active OS Cursor / Any App"]
    O3["Zero Cloud Storage & Zero Telemetry"]
  end

  IN --> CORE --> SHELL --> OUT
```

---

## Core Engine Modules

| Module | Layer | Responsibility |
| --- | --- | --- |
| **Multi-Script Layout Engine** | Rust + TypeScript | Physical & Virtual layouts for English, Bangla (Classic, Unicode, Phonetic), and Hindi (Classic, Phonetic). |
| **System Keyboard Hook & Injector** | Rust (Win32 / Native) | Low-level desktop physical key interception, global shortcut detection, and Unicode text injection. |
| **Context-Aware Conjunct & Suggestion Core** | Rust + TypeScript | Dynamic vowel signs, conjunct hints, and offline localized next-word predictions. |
| **OS & On-Device Speech Bridge** | WebSpeech / Android | Connects to OS/browser speech recognition and Android 12+ on-device offline speech packs (bundled desktop Whisper/Vosk planned). |
| **Same Wi-Fi LAN Bridge** | Rust (`std::net`) | Lightweight local HTTP/JSON + PCM server (port `47821`) with QR handshake, embedded Mobile Web Companion, and bidirectional mic control. |
| **Direct Mic Virtual Audio Bridge & VAD** | Rust (`cpal` + RMS VAD) | Streams live 16 kHz mono PCM from paired phone into VB-Audio Virtual Cable / BlackHole / PipeWire via volatile RAM ring buffer (~350 ms) with local adaptive silence auto-stop (`1–600s`) and Background Noise Filter (`Quiet / Normal / Noisy`). |
| **Window, Tray & Single-Instance Core** | Rust + Tauri v2 | Per-user single-instance guard, zero-flash autostart, per-mode window position memory, and System Tray menu. |
| **External Link & Integrity Guard** | Rust (Win32 + SHA-256) | Safe `ShellExecuteW` URL launching on Windows and runtime SHA-256 verification for official Zonu.Win donation destinations. |

---

## Data Flow & Privacy Matrix

| Feature / Component | Processing Location | Network Usage | Stored by Zonu |
| --- | --- | --- | --- |
| **Multi-Script Keyboard & Suggestions** | 100% On-Device | None (Offline) | None (`0 bytes`) |
| **Android 12+ On-Device Speech Fallback** | On-Device (Android 12+) | None when offline pack installed | None (`0 bytes`) |
| **OS / Browser Speech Recognition** | Device OS / Browser API | OS speech provider only (never Zonu) | None (`0 bytes`) |
| **Same Wi-Fi Phone-to-PC Bridge** | Private Local Wi-Fi LAN | Local router HTTP/JSON only | None (`0 bytes`) |
| **Direct Mic (`Ctrl+Alt+D`) Audio & VAD** | Local Wi-Fi LAN + PC Volatile RAM (~350 ms) | Local router PCM only (0 cloud, 0 disk recording) | None (`0 bytes`) |
| **Engine Settings & Shortcuts** | Local Device Storage | None | None (`0 bytes`) |
| **Update Manifest Check** | Client-side comparison | Static `GET /version.json` only (zero user IDs) | None (`0 bytes`) |
| **Website SHA-256 Verifier** | Browser WebCrypto RAM | `0 bytes` uploaded | None (`0 bytes`) |

---

## Build & Performance Profile

- **Release Cargo Profile:** `opt-level = "z"`, `lto = true`, `codegen-units = 1`, `panic = "abort"`, `strip = true`.
- **Memory Discipline:** Trims working set when minimized to the System Tray and constrains WebView heap headroom so background footprint stays minimal.
- **No Electron Overhead:** Uses native system webviews — **WebView2** (Windows), **WKWebView** (macOS), **WebKitGTK** (Linux), and **Android WebView** — keeping installers ultra-compact (1.62 MB–3.99 MB on desktop).
