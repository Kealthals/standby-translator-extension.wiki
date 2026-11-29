# Troubleshooting & FAQ

Most connection issues take less than a minute to fix using the **Local Server Setup & Troubleshooter** in **Options → Connection Settings**.

---

## 1. `HTTP 403 Forbidden` / `CORS blocked`

**Symptom**: Step 1 (*Local server reachable*) passes, but Step 2 (*Extension CORS origin allowed*) fails with `HTTP 403 Forbidden`, or translations fail with `403`.

**Why it happens**: By default, Ollama rejects `POST` requests coming from `chrome-extension://<id>` origins unless `OLLAMA_ORIGINS` is configured.

**Fix**:
- **macOS (`Ollama.app`)**:
  1. Open **Options → Connection Settings**, copy the `launchctl setenv OLLAMA_ORIGINS "chrome-extension://<id>"` command, and run it in Terminal.
  2. **Important**: Quit `Ollama.app` from the macOS menu bar and launch `Ollama.app` again. Simply running `OLLAMA_ORIGINS="*" ollama serve` while `Ollama.app` is already running will fail because port `11434` is already occupied by the desktop app.
- **Windows**: Run the PowerShell `SetEnvironmentVariable` command from Options, then quit Ollama from the system tray and reopen it.
- **Linux**: Run the `systemctl set-environment` + `restart` command from Options.

---

## 2. `Offline` / `Cannot reach Ollama or llama-server`

- Verify your local server is running (`ollama list` or `curl http://localhost:11434/api/version`).
- Check **Endpoint Type** in Options (`Ollama` vs. `llama.cpp llama-server`) and ensure the port matches (`11434` default for Ollama, `8080` common for `llama-server`).
- Remember that only `http://localhost` and `http://127.0.0.1` endpoints are permitted by the extension's privacy sandbox; remote LAN/cloud URLs are intentionally blocked.

---

## 3. `No models` (`0 models installed`)

- Pull at least one model in Terminal:
  ```bash
  ollama pull gemma4:e4b
  ```
- Return to **Options → Connection Settings** and click **Test Connection** (or **Refresh** next to Translation Model).

---

## 4. Selection Popup Doesn't Appear on Certain Pages

- **Browser-restricted pages**: Chrome blocks all extensions from running content scripts on internal `chrome://` pages, `chrome-extension://` pages, and the Chrome Web Store itself. Use the **Toolbar Quick Popup** or **Article Translation** tab to translate text from those pages.
- **Just installed or reloaded the extension?**: Refresh any tabs that were already open before installing/reloading so Chrome injects the content script.

---

## 5. Keyboard Shortcut (`Cmd/Ctrl+Shift+X`) Does Nothing

- Another browser extension may have claimed the same shortcut, or Chrome may have left it unassigned.
- Visit `chrome://extensions/shortcuts`, find **Standby Translator**, and assign your preferred key combination.

---

## 6. Translations Feel Slow

- Enable **No thinking mode (faster, more concise)** in **Options → Translation Settings** so reasoning-capable models (`Gemma 4`, `Qwen 3`, etc.) skip hidden chain-of-thought tokens.
- Use a compact quantized model suited to your RAM/VRAM (such as `gemma4:e4b` / `gemma4:e4b-mlx` or `translategemma:4b`).

---

## Still Need Help?

Open an issue on [GitHub Issues](https://github.com/Kealthals/standby-translator-extension/issues) or email `brain_qiu@hotmail.com` with your OS, server type (`Ollama` or `llama.cpp`), and model name.
