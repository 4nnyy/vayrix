# Vayrix v10.2.0 — 60-Second Quickstart

1. **Download & Verify**
   - Download [`VayrixSetup-10.2.0.exe`](https://github.com/4nnyy/vayrix/releases/download/v10.2.0/VayrixSetup-10.2.0.exe) (`73.5 MB`).
   - Optional verification in PowerShell:
     ```powershell
     (Get-FileHash .\VayrixSetup-10.2.0.exe -Algorithm SHA256).Hash.ToLower()
     # Expected: 44088349ab4f055e0fa8cbd5cba91189ecaa010dcfabd0639b8b44f18b870f4c
     ```
2. **Install (No Admin Required)**
   - Run `VayrixSetup-10.2.0.exe` (if SmartScreen appears, click **More info -> Run anyway**).
   - Future upgrades apply in **1 click** directly from the Floating Notch (`UPDATE`) or **Settings -> About -> Install vX.Y.Z**.
3. **Start Using Immediately (Zero API Key Needed)**
   - Tap **`Alt+Space`** to open the Hybrid Command Palette, or just speak naturally.
   - Try: `"Open VS Code"`, `"Focus workspace"`, `"Organize Downloads"`, `"Set volume 40%"`, `"Click Export"`, or press **`Alt+R`** for Visual Recall.
4. **Optional AI Brain (Multi-Step Planning & Visual Q&A)**
   - Open **Settings -> Engine** and paste a free **Groq** or **Gemini** API key (encrypted locally via Windows DPAPI), or select **Ollama** for 100% local LLM inference.

See [PRIVACY.md](PRIVACY.md) and [EULA.md](EULA.md) for privacy architecture and license terms.
