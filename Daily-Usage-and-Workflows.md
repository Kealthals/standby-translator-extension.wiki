# Daily Usage & Workflows

Standby Translator provides four complementary ways to translate and retain vocabulary depending on what you are reading.

---

## 1. In-Page Selection & Word Lookup

While browsing any normal web page (`http://` or `https://`):

- **Context Menu**: Highlight a word or passage → right-click → choose **Translate with Standby**.
- **Keyboard Shortcut**: Highlight text and press `Cmd+Shift+X` on macOS (`Ctrl+Shift+X` on Windows/Linux). You can customize this shortcut anytime at `chrome://extensions/shortcuts`.
- **Double-Click Single-Word Mode**: Enable **Auto-translate single words on double-click** in Options (or directly in the Toolbar Popup header). Double-clicking a single word translates it immediately, while dragging across sentences never triggers accidental lookups.

### Word vs. Sentence Intelligence
- **Single words** automatically request rich dictionary fields:
  - Primary translation
  - Normalized **Base form** (shown when looking up inflected words like *ate* → *eat*)
  - Part of speech & phonetic pronunciation
  - Up to 3 source-language **Synonyms**
  - Definition & contextual example sentence
  - Optional **Speaker button** (Chrome/system TTS)
- **Sentences & paragraphs** use a streamlined prompt for clean, fast translation without dictionary clutter.

---

## 2. Toolbar Quick Popup

Click the **Standby Translator** icon in the Chrome toolbar when you want to:
- Paste or type text from another app (`Cmd/Ctrl+Enter` submits immediately).
- Swap source and target languages in one click (**Swap**).
- Toggle double-click auto-translation on or off.
- Open **Article Translation** for long-form Markdown or technical documents.
- Click **`?`** to jump straight to **Help & About** in Options.

---

## 3. Pronunciation (System TTS)

In **Options → Translation Settings**:
- Enable **Show pronunciation speaker buttons** to add a speaker button on single-word lookups.
- Optionally enable **Auto-read single words after translation**.
- Adjust **TTS Speed** (`0.5x` – `2.0x`; `0.9x` by default for clear listening practice) and pick a specific **TTS Voice**.
- Test your voice and speed anytime under **Translation Debug Test → Read Test Text**.

---

## 4. Caching & Vocabulary Flashcard Export

Standby Translator caches word and sentence lookups locally in `chrome.storage.local` so repeated lookups return instantaneously (`Cached` badge). Click **Retranslate** on any card whenever you want to bypass the cache with a new model or prompt.

In **Options → Cache Management**:
1. Click **Show Recent Words** to browse your looked-up single words (50 per page, filtered by the selected **Source Language** or across all languages when set to `Auto-detect`).
2. Click **Export Words as Markdown Cards** to download structured study notes (ideal for Obsidian, Logseq, or Notion).
3. Click **Export Words as CSV** to download rows ready for Anki or spreadsheet import.

---

## 5. Prompt & Sampling Customization

- **Prompt Customization** (`Options`): Edit separate System and User prompt templates for single words vs. sentences using `{text}`, `{source_lang}`, and `{target_lang}` placeholders, and preview unsaved edits in **Translation Debug Test**.
- **No Thinking Mode**: Disables reasoning chains (`think: false` on Ollama; `reasoning_effort: "none"` + `enable_thinking: false` on `llama.cpp`) for faster, lower-latency lookups on thinking-capable models.
- **Advanced Settings**: Fine-tune `Temperature`, `Top P`, `Top K`, `Request Timeout`, `Sentence Max Output Tokens`, and `Retry Attempts`.
