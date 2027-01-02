# Security Policy

## Supported Versions

Only the latest official release of **Zonu Voice** receives security updates and fixes.

| Version | Supported |
| ------- | --------- |
| 0.1.x   | Yes       |

## Reporting a Vulnerability

If you discover a security vulnerability in **Zonu Voice**, please **do not** open a public GitHub issue.

Instead, report it privately via email:

- **Email:** [info@zonu.win](mailto:info@zonu.win)
- **Subject:** `[Security] Zonu Voice Vulnerability Report`

Please include:
- A clear description of the issue and potential impact
- Steps to reproduce or a minimal proof of concept
- Your Zonu Voice version and OS version (Windows / macOS / Linux / Android)

We aim to acknowledge reports within **48 hours** and provide updates until a fix is released.

## Binary Integrity Verification

Always verify downloaded installers, packages, and APKs against the official SHA-256 checksums published in [`SHA256SUMS.txt`](./SHA256SUMS.txt) and the [Official Release Manifest](https://voice.zonu.win/version.json):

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

You can also verify any downloaded file locally in your browser (0 bytes uploaded) using the built-in WebCrypto SHA-256 Verifier on the [Official Download Page](https://voice.zonu.win/download).

Only download official binaries from:
- [Official Download Page](https://voice.zonu.win/download)
- [Official GitHub Releases](https://github.com/zonu-win/zonu-voice/releases)

## Security & Privacy Architecture

- **Zero Telemetry & Zero Keystroke Logging:** No analytics SDKs, no crash beacons, no ad trackers, and zero typed text or clipboard data ever leaves your device.
- **No Zonu Speech Servers:** Voice dictation uses your device OS/browser speech engine or Android 12+ on-device offline speech recognition — never Zonu servers.
- **LAN-Only Phone-to-PC Bridge & Direct Mic Audio Privacy:** Same Wi-Fi QR pairing communicates strictly over your local Wi-Fi router via a private HTTP/JSON + PCM bridge (default port `47821`) with optional **Same Wi-Fi Only (LAN Lock)**. **Direct Mic (`Ctrl+Alt+D`)** streams live 16 kHz mono PCM straight into your local virtual audio cable (VB-Audio Virtual Cable, BlackHole, or PipeWire/PulseAudio) through a tiny volatile RAM ring buffer (~350 ms) — **zero cloud relay, zero recording, and zero disk writes**. Auto-Stop on Silence (`1–600s`) and Background Noise Filter (`Quiet Room` / `Normal` / `Noisy Room`) run 100% locally as Rust RMS math on your PC, and stopping Direct Mic immediately halts phone microphone capture.
- **Lightweight Update Manifest Check Only:** Update checks fetch only the static public `/version.json` manifest with zero user identifiers, cookies, or telemetry.
- **SHA-256 Verified Voluntary Donations:** Built-in payment addresses are verified at runtime against an embedded SHA-256 integrity digest.
