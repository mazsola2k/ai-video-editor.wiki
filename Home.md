# The missing AI video workflow: from long-form footage to an editable timeline (MIT)

Most “AI video” products today optimize for the **last mile**: turning already-chosen moments into reels, shorts, and teasers. That’s useful, but it assumes a human has already done the most expensive work: **watching raw footage and deciding what matters**.

For long-form creators and teams (DIY, training, workshops, product demos), the real bottleneck is upstream:

- **60 minutes** of recording routinely becomes **4 to 6 hours** of manual editing  
- backlogs grow fast (it’s normal to accumulate **6 to 12 hours** of raw footage)  
- the opportunity cost is real: content ships late or never  

**Business problem:** we have “reels in seconds,” but we still don’t have a mature on-demand workflow that reliably does **meaningful selection from raw long-form video** and produces something that a professional editing workflow can actually use.

---

## What I built (open-sourced under MIT)

**AI Video Editing Pipeline (MIT):** https://github.com/mazsola2k/ai-video-editor

It is not a “one-click magic export.” It is an automation system that produces an **editable DaVinci Resolve timeline (FCPXML)**, so a human can do the last **5 to 10 percent** of polish without spending hours finding scenes.

**Core promise:**

> Raw long-form → AI scene understanding → compression decisions → Resolve timeline → render and upload

That output choice (timeline over MP4) is intentional. It keeps the workflow compatible with real post-production: you get a timeline you can audit, tweak, and finish.

---

## Where the time savings come from

The pipeline formalizes editing as two steps:

1. **Meaning selection** (what to keep)  
2. **Pacing compression** (how fast to move through everything else)

Instead of asking a model to “edit my video,” it generates **auditable decisions**:

- scene boundaries  
- scene scores  
- classes (interesting / moderate / low / boring / skip)  
- speed assignments (1x to 6x)  

Then it compiles those decisions into an editable timeline.

Once the decision loop is consistent, scaling to many videos becomes mostly **compute-bound** rather than **attention-bound**.

---

## Mermaid 1 — The solution architecture (decision artifacts + control points)

This diagram shows the pipeline stages, the artifacts produced at each step, and the human control point (timeline review in Resolve).

```mermaid
flowchart TB
  V[Raw videos<br/>many files / many hours] --> A[AI analysis<br/>scene boundaries + scores]
  A --> J[(scene_analysis_*.json)]
  J --> X[Clip extraction<br/>ffmpeg + speed ramps]
  X --> C[(ai_clips/...)]
  C --> T[Timeline compilation<br/>FCPXML for Resolve]
  T --> F[(timeline_davinci_resolve.fcpxml)]
  F --> H[Human review in Resolve<br/>final 5-10 percent]
  H --> R[Render H.265 4K]
  R --> U[Upload optional]
```

**Why this matters:** instead of one opaque render, you get intermediate outputs you can inspect, diff, and iterate on (JSON decisions, extracted clips, final timeline).

---

## How “meaning” becomes an editing policy

In long-form editing, the biggest win is not fancy transitions. It is removing low-value time while preserving enough context to remain coherent.

The pipeline uses a simple editorial policy:

- keep key scenes at **1x**  
- compress acceptable context at **2x**  
- heavily compress repetitive/setup segments at **4x**  
- near-skip filler at **6x** or exclude  
- hard **skip** for unusable content  

That is the mechanism that turns **12 hours** of raw footage into **about 40 minutes**: not by “summarizing,” but by applying consistent pacing rules across the whole backlog.

---

## Mermaid 2 — Meaning to pacing as a deterministic decision graph

This is the core value proposition in a way that is easy to reason about and tune.

```mermaid
flowchart LR
  S[Scene] --> Q[Score 1 to 10]
  Q --> D{Class}
  D -->|Interesting| I[1x<br/>keep natural pace]
  D -->|Moderate| M[2x<br/>keep context]
  D -->|Low| L[4x<br/>compress repetition]
  D -->|Boring| B[6x or exclude<br/>remove dead time]
  D -->|Skip| K[remove]
  I --> O[Timeline]
  M --> O
  L --> O
  B --> O
  K --> O
```

---

## Implementation: designed for production-style workflows

The repository is organized as an operational pipeline:

- `run_pipeline.py` — orchestrates end-to-end  
- `analyze_advanced.py` — scene analysis (feature extraction + object detection; produces JSON)  
- `extract_scenes.py` — FFmpeg extraction (speed ramps + audio normalization; produces MKV clips)  
- `export_resolve.py` — timeline compiler (teaser/intro/main/outro + music + fades; outputs FCPXML)  
- `render_youtube.py` — Resolve API render automation (H.265 NVIDIA, 4K, about 30 Mbps)  
- `upload_youtube.py` — OAuth2 upload (privacy, playlist)  
- `apply_lut_resolve.py` — optional LUT automation  

This structure makes it straightforward to extend: swap the scoring model, add new scene classes, change compression rules, or replace the timeline generator while keeping the same artifacts and interfaces.

---

## Mermaid 3 — Timeline assembly (multi-lane media, not a single render)

This diagram explains what the pipeline is actually constructing: a timeline with structure and multiple lanes, not just a concatenation of clips.

```mermaid
flowchart TB
  C[Extracted clips] --> S[Select and order clips<br/>optionally dedupe]
  S --> P[Assemble program<br/>Teaser to Intro to Main to Outro]
  P --> A[Add audio lanes<br/>teaser music and background music<br/>fades and crossfades]
  A --> W[Watermark lane and transitions]
  W --> FCPXML[Output FCPXML timeline<br/>Resolve import]
```

---

## Why this direction is useful (for engineers)

This project is interesting because it treats editing as a **systems problem**:

- clear inputs and outputs  
- intermediate artifacts for debugging and iteration  
- deterministic compilation step (timeline generation)  
- model-assisted decisioning (scene scoring and classification)  
- easy knobs to tune (speed mapping, thresholds, teaser length, exclusion rules)  

And it opens up a lot of practical next steps:

- personalization (learn what “interesting” means for a specific creator/channel)  
- narrative constraints (setup to action to payoff)  
- audio-aware importance scoring (speech, tool sounds)  
- lightweight review UI before exporting the timeline  