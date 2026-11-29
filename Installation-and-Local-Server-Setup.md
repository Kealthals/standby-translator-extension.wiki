# Installation & Local Server Setup

Standby Translator runs entirely against a local LLM server (**Ollama** or **`llama.cpp`**) on `localhost` or `127.0.0.1`. Follow the steps below to install the extension and connect your local model.

---

## 1. Install the Extension

### Option A: Chrome Web Store (Recommended)
Install directly from the official Chrome Web Store listing:
- **[Standby Translator on Chrome Web Store](https://chromewebstore.google.com/detail/nooffddalligebmejbhoallgcemjfopi)**

### Option B: From a GitHub Release ZIP
1. Download the latest `standby-translator-x.y.z.zip` from [Releases](https://github.com/Kealthals/standby-translator-extension/releases) and extract it to a permanent folder.
2. Open Chrome and navigate to `chrome://extensions/`.
3. Enable **Developer mode** in the top-right corner.
4. Click **Load unpacked** and select the extracted folder.

### Option C: From Cloned Repository Source
1. Clone the repository:
   ```bash
   git clone https://github.com/Kealthals/standby-translator-extension.git
   ```
2. Open `chrome://extensions/`, enable **Developer mode**, click **Load unpacked**, and select the **`src/`** folder inside the cloned repository.

---

## 2. Configure Your Local LLM Server

Chrome extensions send HTTP requests with an `Origin: chrome-extension://<extension-id>` header.

> **Tip**: Open **Standby Translator → Options → Connection Settings** to see commands pre-filled with your exact `chrome-extension://<id>` origin and one-click **Copy** buttons.

### Backend A: Ollama

#### Step 1 — Allow the Extension CORS Origin

* **macOS (`Ollama.app` Menu-Bar App — Recommended)**:
  1. Run in Terminal:
     ```bash
     launchctl setenv OLLAMA_ORIGINS "chrome-extension://*"
     ```
     *(Or replace `chrome-extension://*` with the exact `chrome-extension://<id>` shown in Options.)*
  2. Click the Ollama icon in the macOS top menu bar → **Quit Ollama**, then reopen **Ollama.app** so it picks up the environment variable.

* **Windows (PowerShell — Permanent User Setting)**:
  1. Run in PowerShell:
     ```powershell
     [Environment]::SetEnvironmentVariable("OLLAMA_ORIGINS", "chrome-extension://*", "User")
     ```
  2. Quit Ollama from the Windows system tray and launch Ollama again.

* **Linux (`systemd` Service)**:
  ```bash
  sudo systemctl set-environment OLLAMA_ORIGINS="chrome-extension://*" && sudo systemctl restart ollama
  ```
  *(To persist across reboots, run `sudo systemctl edit ollama` and add `Environment="OLLAMA_ORIGINS=chrome-extension://*"` under `[Service]`.)*

* **Terminal CLI Session (Any OS)**:
  Quit any running desktop/service instance first so port `11434` is free, then run:
  ```bash
  OLLAMA_ORIGINS="chrome-extension://*" ollama serve
  ```

#### Step 2 — Pull a Translation Model

```bash
# Great all-around model for dictionary cards, sentences, articles, and UI packs:
ollama pull gemma4:e4b

# Dedicated lightweight translation model (especially strong for Article Mode):
ollama pull translategemma:4b
```

---

### Backend B: `llama.cpp` (`llama-server`)

Start `llama-server` with a local `.gguf` model on `127.0.0.1` or `localhost`:

```bash
# macOS / Linux
llama-server -m ./your-model.gguf --host 127.0.0.1 --port 8080

# Windows (PowerShell)
.\llama-server.exe -m .\your-model.gguf --host 127.0.0.1 --port 8080
```

In **Options → Connection Settings**:
1. Set **Endpoint Type** to `llama.cpp llama-server`.
2. Set **Local API Endpoint** to `http://127.0.0.1:8080`.

---

## 3. Run the 3-Step Connection Check

In **Options → Connection Settings**, click **Test Connection**. The built-in troubleshooter verifies:
1. **Local server reachable** (`/api/version` on Ollama or `/health` on `llama.cpp`)
2. **Extension CORS origin allowed** (zero-weight `POST` verification to catch `403 Forbidden` issues early)
3. **Translation models installed** (automatically populates the **Translation Model** dropdown)

Once all three checks turn green, select your preferred model and click **Save Settings**.
