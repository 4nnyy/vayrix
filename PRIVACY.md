# Vayrix Privacy Policy

**Creator:** Aniket Kumar Gupta (`Annyy`)  
**Effective Date:** December 2026  

Vayrix is designed with a **local-first privacy architecture**. This policy explains exactly what data is processed on your device and when external requests occur.

## 1. Local-First Processing
- **Voice Activity Detection & Audio:** Microphone audio is analyzed locally on your Windows PC using spectral VAD and WASAPI speaker echo monitoring. Audio is never continuously recorded or stored to disk.
- **Local Commands & File Operations:** App launching, window tiling, folder management, Explorer context, Undo history, and system status commands execute 100% locally on your PC with zero external network traffic.
- **Browser DOM Bridge:** The optional companion extension communicates strictly over your PC's loopback interface (`127.0.0.1:17654`) using a per-installation random bearer token and strict extension-origin verification. Browsing history is never uploaded to Vayrix servers.

## 2. Credentials & Local Storage
- Configuration, learned local shortcuts, and optional provider credentials are stored exclusively inside your Windows user profile (`%USERPROFILE%\.vayrix\`).
- Secret keys are encrypted at rest using **Windows DPAPI** (`CryptProtectData`) bound to your Windows account and are never written in plaintext or bundled into executables.
- Password managers (`1Password`, `Bitwarden`, `KeePass`, `LastPass`, `Dashlane`) and sensitive files (`.env`, private keys, credential stores) are blocked by default from screen capture and file tools.

## 3. Optional Cloud AI Requests
When you choose to configure an optional cloud AI provider (or speech transcription provider) for complex reasoning or screen understanding, only the text or screen context required for that specific request is transmitted directly to your chosen provider over HTTPS/TLS. If you run in **Local-Only** or **Local Ollama** mode, zero prompt data leaves your machine.

## 4. Telemetry & Control
- Vayrix maintains a local-only execution log (`%USERPROFILE%\.vayrix\runs.jsonl`) on your PC for latency diagnostics and self-improvement. You may inspect or delete `%USERPROFILE%\.vayrix\` at any time.
- Vayrix does not sell user data, run third-party ad trackers, or upload background screen recordings.
