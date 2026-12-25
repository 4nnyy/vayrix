# Vayrix v9.5 — Quick-Start Guide

**Crafted by Aniket Kumar Gupta (`Annyy`) · Windows 10 / 11 (x64)**

Vayrix is a local-first voice, screen, visual memory, and workspace operator built natively for Windows.

---

## 1. Installing Vayrix

1. Download **`VayrixSetup-9.5.0.exe`** from [GitHub Releases](https://github.com/4nnyy/vayrix/releases/latest).
2. *(Optional)* Verify file integrity against `SHA256SUMS.txt`:
   ```powershell
   Get-FileHash .\VayrixSetup-9.5.0.exe -Algorithm SHA256
   ```
   Expected SHA-256: `4a635480d9c92c45dc3ed0d450d52a7e60f4bba92857ec496a082067e5a306cb`
3. **Windows SmartScreen Note:** Because early independent builds are not yet EV code-signed, Windows SmartScreen may show *"Windows protected your PC"*. Click **More info → Run anyway** after verifying the SHA-256 hash.
4. On first launch, the **4-step Onboarding Wizard** guides you through Local Instant, Local Ollama, or Hybrid AI mode.

---

## 2. Two Ways to Run Vayrix

| Mode | Setup Time | What Works |
| :--- | :---: | :--- |
| **Local Instant (Zero Key)** | `0 sec` | `<15 ms` app launching, window tiling/split, Core Audio volume/brightness, 160 built-in shortcuts, instant Click-Again, Explorer file ops, 1-click Undo, `8.7 ms` Native Windows OCR click, `Alt+R` Zero-Cloud Visual Recall & Work Digest, Smart Project Finder, and 100% offline Windows Speech fallback. |
| **Full Hybrid AI (Optional Free Key)** | `~30 sec` | Everything above **plus** hedged Whisper-v3/Turbo English/Hindi/Hinglish voice (`300 ms` adaptive VAD), structured product/feature comparison tables, PDF/DOCX/XLSX analysis, YouTube/Gmail digests, `Alt+Shift+S` visual Q&A, and 46-tool autonomous Brain. |

> **Optional Free API Key:** Create a free key at [console.groq.com](https://console.groq.com) (`gsk_...`) or [aistudio.google.com](https://aistudio.google.com) (`AIza...`) and paste it in **Preferences → AI**. Vayrix auto-detects the provider and encrypts keys per-user using **Windows DPAPI** — keys never leave your PC except to your chosen provider.

---

## 3. Essential Shortcuts & Commands to Try First

- **`Alt + Space`** — Open the Hybrid Command Palette anywhere (type `clip` for RAM-only clipboard history, `recall ...` for screen memory).
- **`Alt + R`** — Open Zero-Cloud Visual Recall & Offline Work Digest (opt-in local screen search powered by WinRT OCR + SQLite FTS5).
- **`Alt + Shift + S`** — Snip any screen region and ask about an error, chart, or UI element.
- **`Esc × 2`** *(or say **"Stop"**)* — Instant cancel & abort.

Try speaking or typing:
1. `"Focus workspace · Mute mic · Set volume 50%"`
2. `"Organize Downloads"` *(then click **UNDO** on the notch toast to revert cleanly)*
3. `"Click Export"` *(inside any desktop app — uses Native Windows OCR)*
4. `"Ek baar aur click karo"` / `"Click again"` *(instant `<10 ms` repeat click)*
5. `"Open my <project> project"` *(locates existing local coding repos & opens in VS Code)*

---

## 4. Optional Browser Companion & IDE MCP Server

- **Browser Extension (Brave / Chrome / Edge):** Right-click the Vayrix Tray Icon → **Install Browser Extension…** → load unpacked folder in `chrome://extensions` / `brave://extensions` / `edge://extensions` (loopback `127.0.0.1` + per-install token).
- **15-Tool MCP Server (Cursor / Claude / VS Code):** Open **Preferences → About → Copy MCP Config** to plug Vayrix's 15 local desktop tools directly into your IDE.

---

## 5. Reporting Issues & Feedback

Open an issue on [github.com/4nnyy/vayrix/issues](https://github.com/4nnyy/vayrix/issues). Type **`diagnostics`** in Vayrix to copy a zero-secret environment summary (OS, resolution, mic calibration, integrity check).
