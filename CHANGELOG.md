# Changelog

All notable changes to **Zonu Voice** by **Zonu.Win (Zonu Organisation)** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-28

First official multi-platform release of **Zonu Voice** for **Windows 10/11 (`x64`)**, **macOS Universal (Apple Silicon & Intel)**, **Linux (`x64` — `.deb`, `.rpm`, `.AppImage`)**, and **Android 10+ (Universal `.apk`)**, plus a zero-install **Mobile Web Companion** over Same Wi-Fi.

### Added
- **Multi-Script Keyboard Engine (6 Layouts)** — Physical (hardware-mapped dual-script legends) and Virtual (touch-friendly full grid) layouts for **English**, **Bangla Classic**, **Bangla Unicode**, **Bangla Phonetic**, **Hindi Classic**, and **Hindi Phonetic** with context-aware vowel signs, conjuncts, localized next-word suggestions, double-tap Shift-Lock, fixed-height Number Pad, emoji/symbol picker, clipboard history, text-editing pad, and customizable toolbar controls.
- **OS & On-Device Voice Typing** — Live dictation in Bangla, Hindi, and English powered by OS/browser speech recognition on desktop and Android's `SpeechRecognizer` (with Android 12+ on-device offline fallback when supported), plus **Continuous Voice Listening**, optional **Mic Start/Stop Sound**, and **Auto-Stop Mic Timer** (`2s`, `3s`, `5s`, `10s`, `15s`, `30s`, or custom `1–300s`) accessible from both Engine Settings and the keyboard toolbar.
- **Floating Keyboard & Only Voice Pill** — 8-direction resizable **Floating Virtual Keyboard** on desktop with one-click **Minimize App & Keep Keyboard**, slim **Only Voice** desktop capsule with 5-second auto-hiding controls and System Tray docking, and mobile long-press curved 3-action voice arc (**Close**, **Backspace**, **Expand**).
- **Same Wi-Fi Phone-to-PC LAN Bridge & Direct Mic (`Ctrl+Alt+D`)** — Embedded Rust `std::net` local HTTP/JSON + PCM server (default port `47821`) with QR code pairing, embedded **Mobile Web Companion**, remote voice typing (`Ctrl+Alt+M`), and **Direct Mic (`Ctrl+Alt+D`)** streaming live 16 kHz phone mic audio straight into a virtual audio cable (**VB-Audio Virtual Cable**, **BlackHole**, or **PipeWire/PulseAudio**) for ChatGPT Voice, Discord, Zoom & OBS with zero typing, zero recording (volatile RAM ring buffer), **Auto-Stop on Silence (`1–600s`)**, and **Adaptive Background Noise Filter** (`Quiet Room` / `Normal` / `Noisy Room`).
- **Full Cross-Platform Packaging** — Official releases for **Windows** (NSIS Setup `.exe`, Enterprise `.msi`, Portable `.exe`), **macOS** (Universal `.dmg` for Apple Silicon & Intel), **Linux** (`.deb`, `.rpm`, Portable `.AppImage`), and **Android** (permanently signed Universal `.apk` for `arm64-v8a`, `armeabi-v7a`, `x86_64`), all verified in [`SHA256SUMS.txt`](./SHA256SUMS.txt).
- **System Tray & 7 Customizable Global Desktop Shortcuts** — System-wide hotkeys (`Ctrl+Alt+L`, `Ctrl+Alt+M`, `Ctrl+Alt+D`, `Ctrl+Alt+V`, `Ctrl+Alt+K`, `Ctrl+Alt+F`, `Ctrl+Alt+T`), silent Windows autostart, single-instance Win32 mutex, and 6-tab **Engine Settings** with platform-native **Default Keyboard & Permissions** setup and dedicated **Direct Mic** controls.
- **Privacy-First Architecture & SHA-256 Verified Donations** — Zero telemetry, zero keystroke logging, Day/Dark themes, and runtime SHA-256 verification for official Zonu.Win donation destinations.

### Security & Stability
- **Win32 `ShellExecuteW` External Link Handling** — Clean, zero-shell-injection external URL opening for Developer Portal, Zonu Organisation, and support links on Windows Desktop.
- **Per-Session Single-Instance Guard** — Prevents duplicate desktop instances and restores the active window cleanly when relaunched.
- **Strict LAN Isolation** — Optional **Same Wi-Fi Only (LAN Lock)** keeps phone-to-PC voice packets inside your private local router.
