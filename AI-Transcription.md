# AI Transcription

AnchorCast listens to the preacher in real time, transcribes the sermon, and automatically detects Bible verse references — displaying them on screen without any manual input.

---

## How It Works

1. AnchorCast captures audio from your microphone or audio interface
2. The audio is transcribed to text in real time (via Whisper AI or Deepgram)
3. The transcript is scanned for Bible references using the detection engine
4. Matching verses are shown in the **AI Detections** panel
5. Click **Present** on any detection to send it live to the projection screen

---

## Transcription Modes

### 🔵 Online Mode — Deepgram (Best Accuracy)

- Requires a free [Deepgram API key](https://console.deepgram.com/)
- Sub-300ms latency — nearly instant
- Works with any microphone quality
- **Requires internet connection**

**Setup:**
1. Go to [console.deepgram.com](https://console.deepgram.com/) and create a free account
2. Generate an API key
3. In AnchorCast: **Settings → Audio & AI → Transcription Source → Online (Deepgram)**
4. Paste your API key

### 🟡 Offline Mode — Local Whisper AI (No Internet)

- Runs entirely on your computer — no internet required
- Uses OpenAI Whisper (small.en model, ~244 MB)
- Works with any microphone
- Slightly higher latency (~2–5 seconds) depending on your CPU

**Setup:**
1. Go to **Settings → Audio & AI**
2. Click **Set Up Now** if Whisper is not installed
3. The app will download and configure Whisper automatically
4. Select **Offline (Local Whisper)** as the transcription source

---

## Starting Transcription

1. Select your microphone in **Settings → Audio & AI → Microphone**
2. Press **▶ Start Transcript** (top-left of the app)
3. The Live Transcript panel begins showing live sermon text
4. Detected verses appear in the **AI Detections** panel automatically

Press **■ Stop Transcript** to end the session. The transcript is auto-saved.

---

## AI Detections Panel

Each detected verse shows:

- **Reference** — e.g. `JOHN 3:16`
- **Transcript snippet** — the text that triggered the detection
- **Confidence** — `DIRECT` (exact quote) or `PARAPHRASE`
- **Actions:**
  - **▶ Present** — sends the verse live to the projection screen
  - **+ Scheduled** — adds it to the service schedule
  - **↺ Review** — opens the verse for review/correction

---

## Detection Modes

| Mode | Description |
|---|---|
| **Auto** | Detected verses are automatically sent to Program Preview |
| **Manual** | Detections appear in the panel but require you to click Present |

Switch between modes using the **Auto / Manual** toggle in the Schedule toolbar.

---

## Biblical Word Correction

AnchorCast includes a built-in Biblical word correction dictionary that improves transcription accuracy for names and places that speech engines often get wrong:

- Hezekiah, Zephaniah, Deuteronomy, Nehemiah
- Philippians, Thessalonians, Corinthians
- Melchizedek, Gethsemane, Bethlehem

These corrections are applied automatically at the transcription pipeline level.

---

## Whisper Model Manager

You can switch between different Whisper models in **Settings → Audio & AI → Whisper Model Manager**:

| Model | Size | Speed | Accuracy |
|---|---|---|---|
| tiny.en | ~39 MB | ⚡⚡⚡ Fast | Good |
| base.en | ~74 MB | ⚡⚡ Balanced | Better |
| **small.en** | ~244 MB | ⚡ Slower | **Best** (recommended) |

Models marked with ✓ are installed. Click **↓ Download** to install additional models.

---

## Sermon Notes

After each service, AnchorCast can generate structured sermon notes from the transcript:

1. Go to **Tools → Generate Sermon Notes** (or click the Notes button in the transcript panel)
2. Select the transcript to use (current session or a saved one)
3. Click **Generate** — AI creates a structured outline with key points, verses, and themes
4. Export or copy the notes

---

## Adaptive Memory

AnchorCast learns from each service to improve accuracy over time:

- **Speaker Profiles** — learns vocabulary and accent patterns per speaker
- **Correction Rules** — remembers corrections you make to improve future sessions
- **Custom Vocabulary** — add church names, recurring phrases, and domain-specific terms

Manage from **Settings → Audio & AI → Adaptive Intelligence Suite**.
