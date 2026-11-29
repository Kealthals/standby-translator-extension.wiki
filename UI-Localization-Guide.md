# UI Localization (LLM i18n)

Instead of shipping static translation bundles limited to a handful of languages, Standby Translator can **localize its entire interface into your preferred language using your own local LLM** and cache the resulting pack locally.

---

## Supported Languages

In **Options → UI Preferences → Extension UI Language (LLM)**:

- **English (Built-in)**: Instant and 100% offline (`0` LLM calls).
- **11 Preset Languages**:
  - Simplified Chinese (`简体中文`), Traditional Chinese (`繁體中文`), Japanese (`日本語`), Korean (`한국어`), Spanish (`Español`), French (`Français`), German (`Deutsch`), Russian (`Русский`), Portuguese (`Português`), Arabic (`العربية`), and Italian (`Italiano`).
- **Custom Language…**: Choose `Custom language…` and enter *any* language name (for example, `Tiếng Việt`, `Nederlands`, `Polski`, `Türkçe`, or `ไทย`).

---

## How It Works

1. **One-Time Batched Generation**:
   - Select your target language in **Options → UI Preferences** and click **Apply UI Language**.
   - Standby Translator translates the canonical English UI catalog in compact flat-JSON batches (`format: "json"`, thinking disabled) and saves the validated pack in `chrome.storage.local` (`ui_locale_state`).
   - Progress updates live (`Generating ... (X/Y batches)…`). If a run is interrupted mid-way, completed batches are already saved so clicking **Apply UI Language** again resumes from the remaining keys.
2. **Zero Runtime LLM Overhead**:
   - Opening the Toolbar Popup, In-Page Selection Card, Article Translation tab, Context Menu, or Options page reads the cached pack synchronously from local storage with **0 LLM requests**, and already-open tabs update live via `chrome.storage.onChanged`.
3. **Placeholder Safety Validation**:
   - Every translated entry is checked to ensure dynamic tokens such as `{count}`, `{current}`, `{total}`, `{model}`, `{port}`, and `{origin}` remain character-for-character intact. Any entry that omits a required placeholder automatically falls back to its built-in English string so UI formatting never breaks.
4. **Smart `sourceHash` Delta Updates**:
   - Each cached string stores a hash of its English source text. When you upgrade Standby Translator and new UI strings are introduced, clicking **Apply UI Language** reuses all unchanged strings instantly and **only translates the new or modified strings**.
5. **Regenerate Pack**:
   - Switched to a stronger local model? Click **Regenerate Pack** to re-translate the entire UI pack fresh with the newly selected model.
