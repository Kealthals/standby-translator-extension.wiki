# Privacy & Security

Standby Translator is built for people who want AI translation **without sending their reading history, documents, or internal text to third-party cloud APIs**.

---

## Network & Host Permissions

In [`src/manifest.json`](https://github.com/Kealthals/standby-translator-extension/blob/main/src/manifest.json), `host_permissions` are restricted exclusively to loopback addresses on your own computer:

```json
"host_permissions": [
  "http://localhost/*",
  "http://127.0.0.1/*"
]
```

- **No developer servers**: Standby Translator operates zero backend servers.
- **No analytics or telemetry**: There are no tracking SDKs, crash reporters, or usage beacons.
- **No remote code or CDNs**: Runtime code has zero npm dependencies, and all UI/Markdown libraries (`marked`, `DOMPurify`, Salesforce Lightning Design System CSS) are bundled locally inside `src/lib/` with restrictive HTML sanitization (`DOMPurify` allowlist blocking scripts, inline handlers, unsafe URL schemes, and external images).

---

## Chrome Permissions Explained

| Permission | Why It Is Needed |
| :--- | :--- |
| `contextMenus` | Adds the **Translate with Standby** right-click action when text is selected. |
| `activeTab` | Reads selected text and displays the translation card on the active page when triggered. |
| `storage` | Saves your preferences (`chrome.storage.sync`), translation cache, and generated UI language packs (`chrome.storage.local`) locally in your browser profile. |
| `tts` | Plays optional single-word pronunciation through Chrome/OS text-to-speech voices when enabled. *(Note: Depending on your OS voice selection, certain system TTS voices may be network-backed by your OS vendor.)* |

---

## Local Data Lifecycle & User Control

- **Translation Cache**: Single-word and sentence lookups are cached in `chrome.storage.local` for fast repeat lookups and flashcard export. You can clear expired entries or wipe the entire cache anytime in **Options → Cache Management**.
- **Article Translation**: Source text and translated chunks in **Article Translation** live strictly in page memory for that open tab and are **never** written to persistent storage.
- **Full Removal**: Uninstalling the extension removes all extension-managed storage in Chrome.

---

## Contact

For privacy or security questions, email `brain_qiu@hotmail.com`.
