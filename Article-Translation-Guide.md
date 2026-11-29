# Article Translation Guide

Click **Article Translation** in the Toolbar Popup to open Standby Translator's full-tab split-screen workspace designed for long technical posts, documentation, RFCs, and Markdown articles.

---

## Key Capabilities

### 1. Live Token Streaming With Stable Reading Scroll
- Streams partial output live over NDJSON (Ollama `/api/chat`) and SSE (`llama.cpp` `/v1/chat/completions`) with a 45-second idle-stall safety timer that resets on every incoming token.
- Renders progressive Markdown in-place with scroll-anchoring disabled on queued chunks, so **you can start reading chunk 1 or chunk 2 immediately while subsequent chunks stream below without the page shifting under your eyes**.

### 2. Plain-Markdown Prompting Across All Models
- **`TranslateGemma` models**: Automatically uses TranslateGemma's dedicated single-turn plain-Markdown translation template (`temperature <= 0.1`).
- **General models (`Gemma 4`, `Qwen`, `Mistral`, `Llama`, etc.)**: Uses a structure-preserving plain-Markdown system + user prompt (`temperature <= 0.2`) on both Ollama and `llama.cpp` — avoiding JSON-escaping overhead on long passages.
- **Dedicated Article Model**: Article Mode remembers its own model and explicit language pair (`articleModel`, `articleSourceLang`, `articleTargetLang`) independently from quick word lookups.

### 3. Structure-Aware Markdown Chunking
Long articles are split into sequential chunks (~1,800 characters) that respect Markdown block boundaries:
- **GFM Tables**: Tables fitting within a chunk stay whole; oversized multi-row tables split cleanly between rows, automatically repeating the 2-line `header + delimiter` row so every chunk renders as a valid table, and **seamless table merging** removes the repeated headers when you click **Copy** or **Download `.md`**.
- **Lists & Headings**: Keeps nested bullet/numbered lists intact and pairs ATX headings (`#`–`######`) with their following paragraph, list, or table so headings are never stranded at the end of a chunk.
- **Zero-Inference Code-Block Passthrough**: Fenced (` ``` `) and 4-space indented code blocks are never split mid-fence, and chunks consisting purely of code bypass the LLM completely (`0ms`, `100%` exact code preservation).

### 4. Interactive Run Controls & Export
- **Stop → Resume**: Pause an active run at any time with **Stop**, then continue from the exact incomplete chunk with **Resume (chunk N)** — or click **Restart article** to translate from chunk 1.
- **Per-Chunk Retranslate**: Click **Retranslate** in any completed chunk's header to regenerate just that section without re-running the rest of the article.
- **Rendered vs. Markdown View**: Toggle between sanitized rendered HTML (with horizontally scrollable wide tables) and raw Markdown source at any time.
- **Copy & Download `.md`**: Copy completed chunks mid-run (**Copy completed**) or export the finished document as a timestamped `.md` file (**Download .md**).

---

## Privacy Note

Article Translation is **strictly session-only**: source articles and translated chunks remain in memory on the open tab and are never written to `CacheService` or browser storage. If you attempt to close the tab during an active run or before copying/downloading completed output, Chrome will prompt you first so work isn't lost accidentally.
