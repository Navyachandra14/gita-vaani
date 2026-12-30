# Real Human Voice Recordings (`audio/`)

Gita Vaani prioritizes **real human recordings** over synthetic speech. Robotic browser `speechSynthesis` is disabled by default.

## How to add real human voice recordings

### Option 1: Commit audio files to this folder (plays automatically for all visitors)
Place `.mp3` (recommended), `.wav`, `.m4a`, or `.ogg` files in this folder named after the entry ID:

- **Full Guidance Narration:** `KQ_0651.mp3`, `KQ_0652.mp3`, ... `KQ_0680.mp3`
- **Sanskrit Shloka Recitation (optional):** `KQ_0651_shloka.mp3`
- **30-Second Reel Dialogue (optional):** `KQ_0651_reel.mp3`
- **Chapter 18 Synthesis (optional):** `CH18_KQ_0651.mp3` ... `CH18_KQ_0680.mp3`

Then list each filename you added inside [`manifest.json`](manifest.json) (for example `["KQ_0651.mp3", "KQ_0654.mp3"]`) so the app discovers your real human recordings instantly with zero 404 network checks.

For example, `audio/KQ_0654.mp3` automatically plays when a user opens **KQ_0654 (BG 2.47 — Exam Anxiety & Result Obsession)**.

### Option 2: Record or upload directly inside Gita Vaani
Open the app, click **Voice Studio** on any guidance card to:
- Record a real human voice directly from your microphone (saved persistently in your browser via `IndexedDB`)
- Upload a single or batch of `.mp3` / `.wav` / `.m4a` / `.ogg` files matched automatically by filename (`KQ_0651.mp3`, etc.)
- Download any recorded clip to drop into this `audio/` folder and commit to Git

### Playback Priority Order
1. **Browser-saved Real Human Recording** (`IndexedDB` — recorded or uploaded in Voice Studio)
2. **Bundled Real Human Audio File** (`./audio/<ID>.mp3`, `./audio/<ID>_shloka.mp3`, `./audio/<ID>_reel.mp3`)
3. **Optional Studio Neural Voice API** (only if you add your own key in **Voice & API Settings**: Sarvam AI for Telugu/Indian English, ElevenLabs for custom/cloned human voices, Gemini 2.5 Flash TTS, or OpenAI TTS)
4. **No silent robovoice fallback** — if none of the above is available, the app prompts you to record/upload a real human voice or connect a Studio Voice provider.
