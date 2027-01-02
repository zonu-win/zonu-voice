# Zonu Voice — Complete User Guide & Controls Reference

Every workspace, keyboard layout, voice timer, floating overlay, Same Wi-Fi control, and global shortcut in **Zonu Voice v0.1.0** explained step by step.

---

## 01 · Getting Started & Workspace Navigation

Zonu Voice is a native **Rust + Tauri v2** desktop and Android companion suite. Launch the app and start typing or dictating in **English**, **Bangla**, or **Hindi** immediately — no account or cloud login required.

- **Desktop Sidebar Workspaces:** `Voice & Keyboard`, `Only Voice`, `Same Wi-Fi Connect`, `Android Companion`, `Floating Keyboard`, `Engine Settings`, `Zonu Organisation`, and `About & Updates`.
- **Mobile Adaptive UI:** Automatically adapts into a touch-first Android experience, hiding desktop-only features like Floating Keyboard and Global Shortcuts.
- **Day & Dark Themes:** Switch cleanly anytime from the header toggle or **Engine Settings → System & Wi-Fi**.

| Control / Workspace | Type | Effect |
| --- | --- | --- |
| **Voice & Keyboard** | Panel | Primary workspace with live editor, multi-script keyboard, smart suggestions, and instant voice mic. |
| **Only Voice** | Panel | Launches the compact floating voice capsule with 5-second auto-hiding controls. |
| **Same Wi-Fi Connect** | Panel | Displays the local Wi-Fi QR code, Mobile Web Companion URL, and pairing status. |
| **Floating Keyboard** | Panel | Detaches an 8-direction resizable virtual keyboard above other desktop apps. |
| **Header Language Switcher** | Quick Switch | Switches instantly between your enabled English, Bangla, and Hindi layouts. |

---

## 02 · Multi-Script Keyboard (Physical & Virtual Modes)

Type naturally in **6 built-in layouts**:
1. **English** (`en-qwerty`)
2. **Bangla Classic** (`bn-bijoy`)
3. **Bangla Unicode** (`bn-probhat`)
4. **Bangla Phonetic** (`bn-phonetic`)
5. **Hindi Classic** (`hi-inscript`)
6. **Hindi Phonetic** (`hi-phonetic`)

### Key Features
- **Physical Mode:** Mirrors a hardware keyboard with English key legends in the corner so touch-typists know which physical key maps to each Bangla or Hindi character.
- **Virtual Mode:** Balanced touch-friendly grid with context-aware vowel signs, conjuncts, and localized word suggestions.
- **Double-Tap Shift (Shift-Lock):** Tap Shift once for a single shifted character, or double-tap Shift to lock it ON continuously; tap once to unlock.
- **Fixed-Height Number Pad (`?123`):** Switch to digits and symbols without the keyboard height jumping.
- **Left-Side Controls Hub:** Access Text Editing (Select, Copy, Cut, Paste, Arrows), Clipboard History, Emoji, Number Pad, Auto-Stop Mic Timer, and toolbar customization (**Edit**).

---

## 03 · Voice Typing, Direct Mic & Auto-Stop Timers

- **OS / Browser Speech Recognition:** Uses your device's built-in speech recognizer on Desktop and Android's `SpeechRecognizer` on Mobile (with **Android 12+ on-device offline fallback** when language packs are installed). Bundled Whisper / Vosk desktop offline models are planned for a future release.
- **Live Listening Bar:** Tapping the green mic icon (or pressing `Ctrl+Alt+M`) replaces the suggestion strip with a live listening indicator and restores suggestions cleanly once stopped.
- **Auto-Stop Mic Timer (Voice Typing):** Toggle ON/OFF from both **Engine Settings → Voice & Mic Timer** and the keyboard toolbar.
  - **OFF:** Stays listening until you stop manually.
  - **ON:** Stops automatically after `2s`, `3s`, `5s`, `10s`, `15s`, `30s`, or any custom duration (`1–300s`).
- **Direct Mic (`Ctrl+Alt+D` — Phone → PC Apps):** Streams paired phone microphone audio over local Wi-Fi straight into a virtual audio cable (**VB-Audio Virtual Cable** on Windows, **BlackHole** on macOS, **PipeWire/PulseAudio** on Linux) so PC voice apps (ChatGPT Voice, Discord, Zoom, OBS) hear your phone as a real mic with zero on-screen typing.
- **Direct Mic Auto-Stop & Background Noise Filter:** In **Engine Settings → Direct Mic**, enable **Auto-Stop on Silence** (`3s–60s` presets or custom `1–600s`) and choose a **Background Noise Filter** (`Quiet Room`, `Normal`, `Noisy Room`) so streaming stops automatically when silent while ignoring light room/fan noise to save phone battery.
- **Continuous Voice Listening & Mic Sound:** Toggle continuous listening and soft start/stop audio chimes in **Engine Settings → Voice & Mic Timer**.

---

## 04 · Floating Keyboard & Only Voice Pill (Desktop & Mobile)

- **Desktop Floating Keyboard:** Resize from all 8 edges/corners and click **Minimize App & Keep Keyboard** so only the keyboard stays floating above other applications.
- **Desktop Only Voice Pill:** Ultra-slim floating mic capsule with a chevron toggle that reveals language, settings, and expand controls for 5 seconds before collapsing, plus a one-click **Minimize to System Tray** button.
- **Mobile Curved Voice Arc:** Long-press the mobile mic key to hide the keyboard and reveal a slim floating pill with a curved 3-action arc (**Close**, **Backspace**, **Expand**).

---

## 05 · Same Wi-Fi Connect & Direct Mic (Phone-to-PC LAN Bridge)

1. Connect your PC and Android phone to the **same local Wi-Fi router**.
2. Open **Same Wi-Fi Connect** on your PC to start the local Rust HTTP/JSON + PCM server (default port `47821`) and show the pairing QR code.
3. Scan the QR code from the **Zonu Voice Android app** (or open the embedded **Mobile Web Companion** URL `http://<pc-lan-ip>:47821/companion?code=<pair-code>` in any mobile browser).
4. **Remote Voice Typing (`Ctrl+Alt+M`):** Clicking the Mic button on your PC in any mode (or pressing `Ctrl+Alt+M`) activates your phone microphone and types recognized Bangla, Hindi, or English text directly at your PC cursor.
5. **Direct Mic (`Ctrl+Alt+D` — Phone → PC Apps):** Streams live 16 kHz phone mic audio straight into VB-Audio Virtual Cable (Windows), BlackHole (macOS), or PipeWire/PulseAudio (Linux) for ChatGPT Voice, Discord, Zoom & OBS with zero typing. Pressing `Ctrl+Alt+M` while Direct Mic is active switches cleanly to Voice Typing.

---

## 06 · Engine Settings, Default Keyboard & Global Shortcuts

Engine Settings is organized into **6 clean sub-tabs**:
1. **Default & Permissions:** Platform-aware setup checklist for Windows (System Keyboard Hook, Microphone, Auto-Start/Tray) or Android (2-step IME Enable/Select, Microphone, Local Wi-Fi).
2. **Keyboard & Layouts:** Enable/disable individual scripts for your switcher and toggle system-wide Physical Keyboard Remapping (Desktop).
3. **Voice & Mic Timer:** Configure Continuous Voice Listening, Mic Start/Stop Sound, and Auto-Stop Mic Timer.
4. **Direct Mic (Desktop Only):** Configure Auto-Stop Direct Mic on Silence (`3s–60s` presets or custom `1–600s`) and adaptive Background Noise Filter (`Quiet Room`, `Normal`, `Noisy Room`) to save phone battery.
5. **System & Wi-Fi:** Day/Dark theme, Auto-Start on Boot, Start in System Tray, Same Wi-Fi Only (LAN Lock), and Android default launch mode (with built-in low-power mobile engine).
6. **Keyboard Shortcuts (Desktop Only):** Customize all 7 global hotkeys (`Ctrl+Alt+L`, `Ctrl+Alt+M`, `Ctrl+Alt+D`, `Ctrl+Alt+V`, `Ctrl+Alt+K`, `Ctrl+Alt+F`, `Ctrl+Alt+T`).
