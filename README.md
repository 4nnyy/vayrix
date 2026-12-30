# Vayrix — Local-First Voice, Screen & Workspace Operator for Windows

> **Say it. Windows does it.** Native Windows 10/11 desktop operator that runs everyday apps, files, music, window layouts, and OCR UI clicks locally in milliseconds — with 1-click Undo, Alt+R Zero-Cloud Visual Recall, 15 local MCP tools, and 1-click SHA-256 auto-updates.

**Live Showcase:** [vayrix-theta.vercel.app](https://vayrix-theta.vercel.app) · **Latest Release:** [`v10.0.0`](https://github.com/4nnyy/vayrix/releases/tag/v10.0.0)

---

## Download (Windows 10 / 11 x64)

- **Installer:** [`VayrixSetup-10.0.0.exe`](https://github.com/4nnyy/vayrix/releases/download/v10.0.0/VayrixSetup-10.0.0.exe) (`73.5 MB`, per-user, no admin rights required)
- **SHA-256:** `612564105a35f709b441c6acccf6a97f18e7ad17a3dcf0503cb7aa79f836be6b`

> **Windows SmartScreen Notice:** Early independent releases are not yet EV code-signed. Verify the SHA-256 checksum above (`certutil -hashfile VayrixSetup-10.0.0.exe SHA256`), then click **More info -> Run anyway**.

---

## Key Capabilities (v10.0.0)

- **1-Click Seamless Auto-Updates:** Checks GitHub Releases automatically, verifies SHA-256 in constant time, and upgrades silently in-place while preserving settings, DPAPI keys, and playbooks.
- **Instant `<25 ms` Universal App Indexer:** Caches all Win32 and Microsoft Store UWP StartApps in RAM on boot — zero PowerShell cold-start delay.
- **RAM-Only Live Screen Context Cache:** Keeps active window OCR & context hot in RAM (`<0.1 ms` reads) while blocking password managers, Incognito, and redacting secrets.
- **Music-Proof Voice Engine:** 16-band spectral VAD + speaker-bleed tracking + auto-ducking across English, Hindi, and Roman Hinglish, plus offline Windows speech fallback.
- **Alt+R Zero-Cloud Visual Recall:** Opt-in local SQLite FTS5 screen memory (`<5 ms` search) and offline Work Digest.
- **15 Local MCP Tools:** Plug Vayrix directly into VS Code, Cursor, Claude Desktop, or Windsurf.

## Open-Source Companion Libraries (MIT)

Two standalone low-level engines extracted from Vayrix are published openly under the MIT License:
- [`4nnyy/win-ocr-fast`](https://github.com/4nnyy/win-ocr-fast) — Zero-download native Windows 10/11 WinRT OCR (~19 ms warm median).
- [`4nnyy/subband-music-vad`](https://github.com/4nnyy/subband-music-vad) — Pure-NumPy 16-band spectral VAD and STFT denoiser for speech over speaker music.

---

## Repository Scope

This repository hosts official compiled Windows releases, SHA-256 checksums, and public documentation (`README.md`, `QUICKSTART.md`, `PRIVACY.md`, `EULA.md`). Application source code remains private.

Designed & engineered independently by **Aniket Kumar Gupta (Annyy)** · [@codewithanny](https://instagram.com/codewithanny)
