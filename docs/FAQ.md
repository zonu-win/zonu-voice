# Zonu Voice — Frequently Asked Questions (FAQ)

## General & Pricing

### 1. Is Zonu Voice completely free with zero subscriptions or ads?
Yes. Zonu Voice is **100% free forever** under the Zonu Voice Freeware License. There are no subscriptions, no locked pro layouts, no ads, no login walls, and zero telemetry.

### 2. What makes Zonu Voice different from standard OS keyboards?
Zonu Voice combines Physical and Virtual Bangla, Hindi, and English keyboards, OS/on-device voice typing, an 8-direction resizable Floating Virtual Keyboard, an Only Voice desktop pill, and a Same Wi-Fi Phone-to-PC microphone bridge in one lightweight Rust + Tauri v2 app.

---

## Keyboard Layouts

### 3. Which languages and keyboard layouts are included?
Zonu Voice ships with **English**, **Bangla Classic**, **Bangla Unicode**, **Bangla Phonetic**, **Hindi Classic**, and **Hindi Phonetic**. You can choose which layouts appear in your quick switcher from **Engine Settings → Keyboard & Layouts**.

### 4. What is the difference between Physical and Virtual keyboard modes?
**Physical mode** mirrors a desktop hardware keyboard with secondary English key legends in the corner so touch-typists know which physical key maps to each Bangla or Hindi character. **Virtual mode** arranges every vowel, consonant, conjunct, and symbol in a clean touch-friendly grid with Shift-Lock and a fixed-height Number Pad.

### 5. How does Shift-Lock work in Virtual keyboard mode?
Tap **Shift** once for a single shifted character, or **double-tap Shift** to lock Shift ON continuously so you can type multiple shifted letters or symbols without tapping Shift each time. Tap Shift once more to unlock.

### 6. Can I customize the keyboard toolbar controls and text-editing pad?
Yes. Open the left-side **Controls** icon inside the keyboard to access Text Editing (Select, Copy, Cut, Paste, Arrow navigation), Clipboard History, Emoji, Number Pad, Floating Mode, and an **Edit** option to show or hide toolbar shortcuts.

---

## Voice & Mic Timer

### 7. Does Zonu Voice support offline voice typing without internet?
All 6 keyboard layouts, smart suggestions, and Same Wi-Fi LAN pairing work **100% offline**. For voice dictation, Android 12+ devices automatically use on-device offline recognition when supported; bundled desktop Whisper/Vosk offline models are planned for a future release.

### 8. How does the Auto-Stop Mic Timer work?
When **Auto-Stop Mic Timer** is OFF, clicking the mic keeps listening until you click it again. Turning it ON lets you pick a fixed duration (`2s`, `3s`, `5s`, `10s`, `15s`, `30s`, or custom `1–300s`) after which the mic stops automatically — and you can toggle or adjust it straight from the keyboard toolbar too.

### 9. What is the Only Voice floating mode?
**Only Voice** shrinks Zonu Voice into a sleek, slim floating microphone pill. On desktop, tapping the arrow reveals language, settings, and expand controls for 5 seconds before tucking back in, plus a one-click **Minimize to System Tray** button. On mobile, long-pressing the mic switches into a compact floating pill with a curved 3-button arc (**Close**, **Backspace**, **Expand**).

---

## Same Wi-Fi Companion

### 10. How does Same Wi-Fi Phone-to-PC voice typing work?
Open **Same Wi-Fi Connect** on your Windows PC to display a local Wi-Fi QR code. Scan it with the Zonu Voice Android companion (or open the embedded Mobile Web Companion URL) on the same Wi-Fi router to link both devices over a private local HTTP/JSON bridge — no cloud servers, no internet required.

### 11. Can I trigger my phone microphone from my PC keyboard?
Yes. Once paired over Same Wi-Fi, clicking the microphone button in any PC mode (**Voice & Keyboard**, **Floating Keyboard**, or **Only Voice**) or pressing `Ctrl+Alt+M` automatically activates your paired phone microphone and streams recognized text straight to your PC.

---

## Security, Privacy & Licensing

### 12. Does Zonu Voice log my keystrokes or upload voice audio to Zonu servers?
Strictly never. Zonu Voice has zero keystroke logging, zero analytics SDKs, and zero Zonu cloud servers. Local LAN pairing stays inside your home/office Wi-Fi router, and speech recognition uses only your OS/browser provider (or Android 12+ on-device recognition) — never Zonu servers.

### 13. How do I verify my downloaded Zonu Voice installer is authentic?
Use the built-in Local Browser SHA-256 Verifier on the [Official Download Page](https://voice.zonu.win/download) — or run `Get-FileHash` (Windows), `shasum -a 256` (macOS), or `sha256sum` (Linux) — and compare the digest against [`SHA256SUMS.txt`](../SHA256SUMS.txt) or the [Official Release Manifest](https://voice.zonu.win/version.json). Everything hashes inside browser memory with `0 bytes` uploaded.

### 14. Which platforms are supported right now?
Zonu Voice `v0.1.0` ships official native packages for **Windows 10/11 (`x64`)** (Setup `.exe`, MSI `.msi`, Portable `.exe`), **macOS Universal** (Apple Silicon & Intel `.dmg`), **Linux (`x64`)** (`.deb`, `.rpm`, `.AppImage`), and **Android 10+** (Universal `.apk`), plus the zero-install **Mobile Web Companion** for Android and iOS browsers over Same Wi-Fi. Download from either the [Official Download Page](https://voice.zonu.win/download) or [GitHub Releases](https://github.com/zonu-win/zonu-voice/releases).

### 15. Can I install Zonu Voice in my school, office, or commercial workspace?
Yes. Zonu Voice is **100% free forever** for personal, academic, studio, and commercial use on unlimited devices. You may share unmodified official installers with matching SHA-256 checksums, while selling or rebranding modified copies is not permitted without written permission.
