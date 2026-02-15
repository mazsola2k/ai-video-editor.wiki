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

> Note: This version avoids Mermaid parsing pitfalls on GitHub (no parentheses, no percent sign, no ellipsis character, no en-dash).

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