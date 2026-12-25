# Vayrix — Local-First Windows Voice, Screen & Visual Memory Operator

**Website & Live Demo:** [vayrix-theta.vercel.app](https://vayrix-theta.vercel.app)  
**Latest Windows Release:** [Download VayrixSetup-9.5.0.exe (73.4 MB)](https://github.com/4nnyy/vayrix/releases/download/v9.5.0/VayrixSetup-9.5.0.exe)  
**Crafted by:** Aniket Kumar Gupta (`Annyy`)

> **Releases & Issue Tracker Repository:** This repository hosts official compiled Windows releases, SHA-256 checksums, quick-start guides, and issue tracking for Vayrix. Proprietary application source code remains private.

---

## Why Vayrix?

Cloud-only desktop assistants take 3–5 seconds just to tile windows, open a folder, or adjust volume — and break the moment music plays on your laptop speakers or Wi-Fi drops.

Vayrix is engineered natively for **Windows 10 / 11 (x64)** using PySide6, Win32, Core Audio WASAPI, and built-in WinRT OCR so everyday actions execute **locally in milliseconds**:

| Capability | Measured Performance |
| :--- | :--- |
| **Local Win32 Execution** | **`<15 ms`** · 160 built-in skills, window splits, Explorer ops, instant Click-Again |
| **Local 22-Intent Router** | **`0.12 ms`** CPU inference · filters background speech & ads locally |
| **Native Windows OCR Clicker** | **`8.7 ms`** warm WinRT OCR · 0 MB extra model downloads |
| **Zero-Cloud Visual Recall (`Alt+R`)** | **`<5 ms`** SQLite FTS5 search + offline Work Digest + automatic Privacy Firewall |
| **Music-Proof Voice Engine** | **16-band FFT** speaker bleed rejection + WASAPI auto-ducking + `300 ms` adaptive VAD + hedged Whisper-v3/Turbo |
| **100% Offline Fallback** | Core actions + built-in Windows Speech keep working with Wi-Fi OFF |
| **IDE & Agent MCP Server** | **15 local MCP tools** (including Smart Project Finder & Work Digest) for Cursor, Claude & VS Code |
| **Reversibility & Privacy** | **1-click inline UNDO** (`SessionUndoStack`), Windows DPAPI key encryption, `.env` & password-manager blocklist |

---

## Download & Verify (v9.5.0)

1. Download **[VayrixSetup-9.5.0.exe](https://github.com/4nnyy/vayrix/releases/download/v9.5.0/VayrixSetup-9.5.0.exe)** (`73.44 MB` · Windows 10 / 11 x64 · no admin rights required).
2. Verify SHA-256 checksum:
   ```powershell
   Get-FileHash .\VayrixSetup-9.5.0.exe -Algorithm SHA256
   ```
   Expected: `4a635480d9c92c45dc3ed0d450d52a7e60f4bba92857ec496a082067e5a306cb`
3. **Windows SmartScreen:** Early independent releases are not yet EV code-signed. If SmartScreen prompts *"Windows protected your PC"*, verify the SHA-256 above and click **More info → Run anyway**.
4. Read [QUICKSTART.md](./QUICKSTART.md) for zero-key setup, shortcuts (`Alt+Space`, `Alt+R`, `Alt+Shift+S`), optional free Groq/Gemini keys, and MCP setup.

---

## Documentation & Legal
- [Quick-Start Guide](./QUICKSTART.md)
- [End-User License Agreement (EULA)](./EULA.md)
- [Privacy Policy](./PRIVACY.md)
- [Report a Bug / Feature Request](https://github.com/4nnyy/vayrix/issues)

---

*Designed & engineered by **Aniket Kumar Gupta (Annyy)**.*