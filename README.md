<div align="center">

```
 ██████╗ ██╗   ██╗███╗   ███╗     ██████╗ ██████╗  █████╗  ██████╗██╗  ██╗
██╔════╝ ╚██╗ ██╔╝████╗ ████║    ██╔════╝██╔═══██╗██╔══██╗██╔════╝██║  ██║
██║  ███╗ ╚████╔╝ ██╔████╔██║    ██║     ██║   ██║███████║██║     ███████║
██║   ██║  ╚██╔╝  ██║╚██╔╝██║    ██║     ██║   ██║██╔══██║██║     ██╔══██║
╚██████╔╝   ██║   ██║ ╚═╝ ██║    ╚██████╗╚██████╔╝██║  ██║╚██████╗██║  ██║
 ╚═════╝    ╚═╝   ╚═╝     ╚═╝     ╚═════╝ ╚═════╝ ╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝
```

# ⚡ AI Real-time GYM Coach

**Pose detection · Rep counting · Live voice coaching — all in your browser**

[![Live Demo](https://img.shields.io/badge/▶_LIVE_DEMO-d4ff00?style=for-the-badge&logoColor=black)](https://realtime-ai-gymtrainer.streamlit.app/)
[![Python](https://img.shields.io/badge/Python_3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white)](https://mediapipe.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-d4ff00?style=for-the-badge)](LICENSE)

---

> *Your form. Analyzed. Corrected. In milliseconds.*  
> Computer vision that watches every rep and tells you exactly what to fix.

</div>

---

## 📌 Table of Contents

- [What It Does](#-what-it-does)
- [Live Pipeline](#-live-pipeline)
- [Exercises](#-exercises)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [How It Works](#-how-it-works)
- [Setup](#-setup)
- [Browser Audio Setup](#-browser-audio-setup)
- [Key Design Decisions](#-key-design-decisions)
- [Limitations](#-limitations)

---

## 🎯 What It Does

| Capability | Detail |
|---|---|
| 🦴 **Pose Detection** | 33 body landmarks tracked per frame via MediaPipe |
| 🔢 **Rep & Set Counting** | State-machine counter for 5 exercises |
| 📊 **Form Scoring** | 0–100% score per frame, skeleton changes green / yellow / red |
| 🎙️ **Voice Coaching** | Groq LLM generates cues, gTTS speaks them aloud in < 1s |
| 👤 **Login & Welcome** | Username-based login, personalized welcome by name |
| 📈 **Workout History** | SQLite database + bar chart visualisation |
| 🏁 **Session Summary** | Post-workout card: total reps, sets, avg form score |

---

## ⚡ Live Pipeline

Every webcam frame passes through this 5-step AI pipeline in **under 100ms**:

```
┌─────────────────┐     ┌──────────────────────┐     ┌───────────────────────┐
│  Webcam Frame   │────▶│   MediaPipe Pose      │────▶│   Exercise Detector   │
│  OpenCV flip +  │     │   Landmarker          │     │   Angle calculations  │
│  colour convert │     │   33 landmarks        │     │   Rep state machine   │
└─────────────────┘     └──────────────────────┘     └───────────┬───────────┘
                                                                   │
                         ┌─────────────────────────────────────────▼──────────┐
                         │              Form Score (0–100%)                    │
                         │   ≥ 80 → 🟢 green  ≥ 50 → 🟡 yellow  < 50 → 🔴 red │
                         └─────────────────────────────────────────┬──────────┘
                                                                    │
                         ┌──────────────────────────────────────────▼─────────┐
                         │                 Voice Coach                         │
                         │   Groq LLM → coaching text → gTTS → MP3 autoplay   │
                         └─────────────────────────────────────────────────────┘
```

---

## 🏋️ Exercises

<table>
<thead>
<tr>
<th align="center">#</th>
<th>Exercise</th>
<th>What It Tracks</th>
<th>Best Camera Angle</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center"><code>01</code></td>
<td><strong>Squats</strong></td>
<td>Knee angle · Back angle · Depth status</td>
<td>Facing camera</td>
</tr>
<tr>
<td align="center"><code>02</code></td>
<td><strong>Push-ups</strong></td>
<td>Elbow angle · Body alignment · Hip position</td>
<td>Side-on</td>
</tr>
<tr>
<td align="center"><code>03</code></td>
<td><strong>Biceps Curls</strong></td>
<td>Elbow angle · Elbow drift · Torso swing</td>
<td>Facing camera</td>
</tr>
<tr>
<td align="center"><code>04</code></td>
<td><strong>Shoulder Press</strong></td>
<td>Elbow angle · Arm extension · Back arch</td>
<td>Side-on</td>
</tr>
<tr>
<td align="center"><code>05</code></td>
<td><strong>Lunges</strong></td>
<td>Front knee angle · Torso angle · Lateral balance</td>
<td>Facing camera</td>
</tr>
</tbody>
</table>

> Each detector picks the **more visible side** (left vs right) using MediaPipe landmark visibility scores.

---

## 🛠 Tech Stack

```
┌─────────────┬──────────────────────────────────────────────────────────────┐
│   LAYER     │  TECHNOLOGY                                                  │
├─────────────┼──────────────────────────────────────────────────────────────┤
│  UI         │  Streamlit 1.54 + streamlit-webrtc 0.64.5                   │
│  VIDEO      │  OpenCV (headless) — frame flip, colour convert, overlays   │
│  VISION     │  MediaPipe Pose Landmarker Full — 33 landmarks @ VIDEO mode │
│  LLM        │  Groq API — llama-3.3-70b-versatile (< 1s inference)       │
│  TTS        │  gTTS — MP3 bytes → base64 → JS Audio autoplay              │
│  DATA       │  SQLite — users + workout history, zero config               │
│  CONFIG     │  python-dotenv — .env for API keys                          │
└─────────────┴──────────────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
AI-REALTIME-GYM-COACH/
│
├── main.py                              # App entry point, Streamlit UI
│
├── core/
│   └── base_exercise.py                 # Abstract base class for all detectors
│
├── detectors/
│   ├── squat.py                         # Squat rep counter + form analysis
│   ├── pushup.py                        # Push-up rep counter + form analysis
│   ├── biceps_curl.py                   # Biceps curl rep counter + form analysis
│   ├── shoulder_press.py                # Shoulder press rep counter + form analysis
│   └── lunges.py                        # Lunges rep counter + form analysis
│
├── ml_models/
│   └── pose_landmarker_full.task        # MediaPipe pose landmark model
│
├── services/
│   ├── auth/
│   │   └── login_wall.py                # Username-based login, creates user in DB
│   ├── coaching/
│   │   ├── llm.py                       # Groq LLM client wrapper
│   │   ├── tts.py                       # gTTS text-to-speech wrapper
│   │   └── voice_pipeline.py            # Orchestrates when and what to speak
│   ├── config/
│   │   └── workout_config.py            # Exercise options, form scoring, LLM prompt
│   ├── persistence/
│   │   └── exercise_repository.py       # SQLite CRUD — users & workout history
│   ├── state/
│   │   └── session_defaults.py          # Streamlit session state initialization
│   ├── tracking/
│   │   └── metrics.py                   # Syncs video metrics, triggers voice events
│   ├── ui/
│   │   └── style_loader.py              # CSS loader, font injector, WebRTC patcher
│   └── vision/
│       └── exercise_video_processor.py  # WebRTC processor, pose detection, overlays
│
├── static/
│   ├── style.css                        # Global dark theme styles
│   └── AdobeClean.otf                   # Custom font
│
├── .streamlit/
│   └── config.toml                      # Streamlit theme config
│
├── .env                                 # API keys (not committed)
├── data.db                              # SQLite database (auto-created)
└── requirements.txt                     # Python dependencies
```

---

## 🔬 How It Works

### Form Scoring

Each exercise has a custom scoring function in `workout_config.py`:

```
score = 100
score -= points  for each bad-form signal detected
  e.g. sagging hips → -20
       too-high squat → -15
       excessive back arch → -25

score ≥ 80  →  skeleton = GREEN
score ≥ 50  →  skeleton = YELLOW
score < 50  →  skeleton = RED
```

Score badge is rendered directly on the video feed (top-right corner).

---

### Rep Counting State Machine

All 5 detectors follow the same pattern:

```
angle crosses DOWN threshold  ──▶  stage = "down"
                                        │
angle crosses UP threshold              │
    + stage == "down"          ──▶  stage = "up"
                                    reps += 1
```

---

### Voice Coaching Pipeline

```
sync_metrics_update()  called every 0.25s
        │
        ▼
VoicePipeline.process_event(event, exercise, metrics)
        │
        ├── _find_form_issue()  →  plain-English form problem
        │
        ├── Rate limiter  →  minor events throttled to once per 5s
        │                    ongoing_form_check skipped if audio queued
        │
        ▼
LLMCoach.give_feedback()  →  Groq API  →  ~10–15 word coaching text
        │
        ▼
TextToSpeech.speak()  →  gTTS  →  MP3 bytes
        │
        ▼
autoplay_audio()  →  base64 encode  →  injected as JS Audio object
```

**Voice event priority:**

| Priority | Event | Fires When |
|:---:|---|---|
| 1 | `login` | Once on first login |
| 2 | `workout_started` | Start Workout clicked |
| 3 | `set_completed` | Reps hit per-set target |
| 4 | `workout_completed` | All sets finished |
| 5 | `no_pose_detected` | MediaPipe loses pose |
| 6 | `ongoing_form_check` | Every 5s during workout |

---

## 🚀 Setup

### Prerequisites

- Python **3.10+**
- A webcam
- A **Groq API key** — free at [console.groq.com](https://console.groq.com)
- Internet connection (Groq API + gTTS both require it)

---

### Installation

**1 — Clone**
```bash
git clone <your-repo-url>
cd AI-REALTIME-GYM-COACH
```

**2 — Virtual environment**
```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

**3 — Install dependencies**
```bash
pip install -r requirements.txt
```

**4 — Environment variables**

Create `.env` in the project root:
```env
GROQ_API_KEY=your_groq_api_key_here
```

**5 — Run**
```bash
streamlit run main.py
```

---

## 🔊 Browser Audio Setup

Browsers block programmatic audio autoplay by default. Enable it once:

<table>
<tr>
<th>Browser</th>
<th>Steps</th>
</tr>
<tr>
<td><strong>Chrome / Edge</strong></td>
<td>Lock icon → Site Settings → Sound → <code>Allow</code></td>
</tr>
<tr>
<td><strong>Firefox</strong></td>
<td>Lock icon → Permissions → Autoplay → <code>Allow Audio and Video</code></td>
</tr>
</table>

---

## 🧠 Key Design Decisions

<details>
<summary><strong>Why MediaPipe over a custom model?</strong></summary>

MediaPipe's pose landmarker runs efficiently on **CPU** — no GPU required. It provides normalized coordinates with per-landmark visibility scores, making it easy to pick the more-visible side of the body and filter occluded landmarks.

</details>

<details>
<summary><strong>Why Groq instead of OpenAI?</strong></summary>

Groq inference is typically **under 1 second** for short prompts — critical for real-time coaching. `llama-3.3-70b-versatile` produces natural, conversational coaching language without excessive verbosity.

</details>

<details>
<summary><strong>Why gTTS over a paid TTS API?</strong></summary>

gTTS is **free** and produces natural-sounding speech sufficient for short coaching cues. The tradeoff: requires internet and offers no voice customization — acceptable for this use case.

</details>

<details>
<summary><strong>Why SQLite?</strong></summary>

**Zero config, no server.** Perfect for a single-user local application. Schema is two tables: `users` and `exercises`. Data persists in `data.db` without any setup.

</details>

---

## ⚠️ Limitations

```
✗  Requires good lighting and a clear background
✗  gTTS needs an active internet connection for every voice cue
✗  Works best when your full body is visible in the camera frame
✗  Push-ups + Shoulder press → side-on camera angle recommended
✗  Squats + Lunges + Biceps curls → facing-camera angle recommended
```

---

## 📦 Dependencies

```
streamlit==1.54.0
streamlit-webrtc==0.64.5
mediapipe==0.10.14
opencv-python-headless==4.10.0.84
pandas==2.2.3
groq>=0.12.0
gtts==2.5.3
python-dotenv==1.2.2
```

---

## 📄 License

```
MIT License — free to use, modify, and distribute.
```

---

<div align="center">

**( AI GYM COACH )**

*Built with MediaPipe · Groq · Streamlit*

</div>
