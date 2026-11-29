# Welcome to the Standby Translator Wiki

**Standby Translator** (`v1.1.0`) is a privacy-first Chrome Manifest V3 extension for instant word, sentence, and progressive full-article translation powered **100% locally** by your own **Ollama** or **`llama.cpp` (`llama-server`)** models — with zero cloud APIs, zero telemetry, and zero API keys.

👉 **[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/nooffddalligebmejbhoallgcemjfopi)**

---

## Documentation Index

| Guide | What You'll Learn |
| :--- | :--- |
| **[[Installation & Local Server Setup\|Installation-and-Local-Server-Setup]]** | Unpacked & Release ZIP setup, macOS/Windows/Linux Ollama CORS configuration, `llama-server` flags, and model recommendations. |
| **[[Daily Usage & Workflows\|Daily-Usage-and-Workflows]]** | Right-click lookup, keyboard shortcuts, double-click word mode, toolbar popup, TTS pronunciation, prompt customization, and Markdown/CSV vocabulary export. |
| **[[Article Translation Guide\|Article-Translation-Guide]]** | Live streaming Markdown translation, GFM table & code-block preservation, `Stop → Resume`, per-chunk `Retranslate`, and `.md` export. |
| **[[UI Localization (LLM i18n)\|UI-Localization-Guide]]** | Translating and caching the extension interface into 11+ preset languages or any custom language using your local model. |
| **[[Troubleshooting & FAQ\|Troubleshooting-and-FAQ]]** | Resolving `HTTP 403` CORS errors, macOS `Ollama.app` port conflicts, missing models, TTS voices, and shortcut bindings. |
| **[[Privacy & Security\|Privacy-and-Security]]** | Manifest permissions explained, localhost-only network boundary, offline bundled assets, and local storage lifecycle. |

---

## Quick Architecture Overview

```text
Browser Surfaces                         Local Inference (Your Machine Only)
┌──────────────────────────────┐         ┌──────────────────────────────────┐
│ • Webpage Selection / Popup  │         │  http://localhost or 127.0.0.1   │
│ • Toolbar Quick Popup        │ ──────► │  • Ollama (/api/generate, /chat) │
│ • Progressive Article Tab    │  HTTP   │  • llama.cpp (/v1/chat/...)      │
│ • Options & 3-Step Checker   │ ◄────── │                                  │
└──────────────────────────────┘         └──────────────────────────────────┘
```

## Support & Feedback

- **GitHub Issues**: [Open an issue](https://github.com/Kealthals/standby-translator-extension/issues)
- **Email**: `brain_qiu@hotmail.com`
