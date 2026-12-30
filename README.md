# Gita Vaani

Personal Bhagavad Gita Wisdom Companion & Real Human Voice Studio.

## What's Inside

- **60 Embedded Wisdom Entries** (works completely offline — single self-contained `index.html` + `data/wisdom_kb.json`):
  - **Applied Telugu Framework (`KQ_0651`–`KQ_0680`)**: Full Telugu devotee queries, Sanskrit shlokas (Telugu script), `భావం` meanings, root cause diagnosis, **Krishna Consciousness Lens**, 5-year-old metaphors, actionable decrees, and structured 30-second reel dialogue scripts (`0–8s Devotee`, `9–22s Krishna`, `23–30s Punchline`).
  - **Chapter 18 Synthesis (`BG 18.41`–`BG 18.70`)**: Concluding philosophical directives (`CH18_KQ_0651`–`CH18_KQ_0680`) covering human nature, renunciation, devotion, buddhi-yoga, and ultimate surrender.
- **Real Human Voice Studio** (zero robovoice by default):
  - **Browser-saved recordings (`IndexedDB`)**: Record your own real human voice directly from your microphone (live waveform visualizer + preview + download) or upload `.mp3` / `.wav` / `.m4a` / `.ogg` / `.webm` clips per entry & slot (`Full Guidance`, `Shloka Chant`, `30s Reel Script`), including batch upload auto-matched by ID.
  - **Bundled repository audio (`audio/`)**: Place recordings like `audio/KQ_0651.mp3`, `audio/KQ_0651_shloka.mp3`, or `audio/KQ_0651_reel.mp3` in `audio/` so every visitor automatically hears real human audio. See [`audio/README.md`](audio/README.md).
  - **Optional Studio Neural Voice APIs** (only used when no human recording exists and you add your own key in **Voice & API**): Sarvam AI (`bulbul:v2` Telugu & Indian English), ElevenLabs (supports custom cloned human voices), Google Gemini 2.5 Flash TTS, and OpenAI Audio TTS (`gpt-4o-mini-tts`).
  - **Robotic browser `speechSynthesis` is OFF by default** (explicit opt-in only inside Voice & API settings).
- **Search, Filters & KB Tools**:
  - Live search across Telugu, Sanskrit, English keywords, verse numbers (`2.47`, `18.66`), and entry IDs (`KQ_0657`).
  - Filter by source collection, life category, or entries with real human voice attached.
  - Import & Export custom JSON knowledge bases directly from the browser.

## Files

- `index.html` — Complete self-contained web app (embedded 60-entry KB + Voice Studio)
- `data/wisdom_kb.json` — Clean unified 60-entry JSON extracted from the Bhagavad Gita Wisdom Framework PDFs
- `audio/README.md` — Filename guide for bundling real human voice recordings