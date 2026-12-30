# Gita Vaani

Personal Bhagavad Gita Wisdom Companion & Real Human Voice Studio.

**Live App:** https://navyachandra14.github.io/gita-vaani/

## What's Inside

- **1,118 Complete Wisdom Entries Across All 18 Chapters** (works on GitHub Pages and offline via `data/wisdom_kb.js`):
  - **KQ Framework (`KQ_0001`–`KQ_1000` + `KQ_0710-ALT` + `KQ_0650_BG330` = 1,002 entries)**: Full Telugu devotee queries, Sanskrit shlokas (Telugu script), `భావం` meanings, root cause diagnosis, **Krishna Consciousness Lens**, 5-year-old metaphors, actionable decrees, and structured 30-second reel dialogue scripts (`0–8s Devotee`, `9–22s Krishna`, `23–30s Punchline`).
  - **Core Shlokas (`BG_CH01_V01`–`BG_CH18_V73` = 86 entries)**: Verse-by-verse Sanskrit shlokas, Telugu meanings, core conflicts, Krishna Consciousness Lens, and domain tags across the Gita.
  - **Chapter 18 Synthesis (`CH18_KQ_0651`–`CH18_KQ_0680` = 30 entries)**: English concluding directives covering BG `18.41`–`18.70` (duties, renunciation, buddhi-yoga, and ultimate surrender).
- **Real Human Voice Studio** (zero robovoice by default):
  - **Browser-saved recordings (`IndexedDB`)**: Record your own real human voice directly from your microphone (live waveform visualizer + timer + preview + download) or upload `.mp3` / `.wav` / `.m4a` / `.ogg` / `.webm` clips per entry & slot (`Full Guidance`, `Shloka Chant`, `30s Reel Script`), including batch upload auto-matched by filename.
  - **Bundled repository audio (`audio/`)**: Place recordings like `audio/KQ_0001.mp3`, `audio/KQ_0001_shloka.mp3`, or `audio/KQ_0001_reel.mp3` in `audio/` and list them in `audio/manifest.json` so every visitor hears real human audio with zero 404 requests. See [`audio/README.md`](audio/README.md).
  - **Optional Studio Neural Voice APIs** (only used when no human recording exists and you add your own key in **Voice & API**): Sarvam AI (`bulbul:v2` Telugu & Indian English), ElevenLabs (supports custom cloned human voices), Google Gemini 2.5 Flash TTS, and OpenAI Audio TTS (`gpt-4o-mini-tts`).
  - **Robotic browser `speechSynthesis` is OFF by default** (explicit opt-in only inside Voice & API settings).
- **Search, Filters & KB Tools**:
  - Live search across Telugu, Sanskrit, English keywords, verse numbers (`2.3`, `12.12`, `18.66`, `18.78`), and entry IDs (`KQ_0001`–`KQ_1000`).
  - Filter by source collection, life category, **Bhagavad Gita Chapter (1–18)**, or **Has Human Voice Only**.
  - Import & Export custom JSON knowledge bases directly from the browser.

## Files

- `index.html` — Web app shell, UI, search/filter engine & Real Human Voice Studio
- `data/wisdom_kb.js` — Fast browser-ready 1,118-entry knowledge base (works on GitHub Pages & `file://`)
- `data/wisdom_kb.json` — Clean formatted 1,118-entry JSON source
- `audio/README.md` — Filename guide for bundling real human voice recordings
- `audio/manifest.json` — List of bundled real human recordings in `audio/`