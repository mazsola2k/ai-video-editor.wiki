# AI Video Editing Pipeline: long-form footage to an editable DaVinci Resolve timeline (MIT)

Repo: https://github.com/mazsola2k/ai-video-editor
License: MIT

---

## Why this project exists

### The problem

Editing long-form footage is an attention tax. The expensive part is not transitions or effects. It is discovery:

- you watch raw footage end-to-end
- you identify the meaningful parts
- you eliminate dead time and repetition
- you establish pacing and structure
- only then you polish in an NLE

A typical 60-minute recording routinely becomes **4 to 6 hours** of manual editing. Multiply by a backlog of sessions and the workflow collapses: footage piles up, consistency drops, and content ships late or never.

### The gap

The market has "AI reels in seconds," but most of those tools optimize the last mile (captions, reframing, templated edits). They usually assume the user has already done the upstream work: **meaningful selection** from raw footage.

### The solution

This project implements an AI-assisted pipeline that converts raw video into an **editable DaVinci Resolve timeline** (FCPXML). It is intentionally not a black-box MP4 generator. Instead it produces **auditable artifacts** at every stage:

- analysis JSON describing what the system saw and decided
- extracted scene clips produced deterministically with FFmpeg
- a compiled FCPXML timeline you can import, inspect, and finish in Resolve
- optional rendering and upload automation

### Why timeline output matters

A timeline is a professional handoff format:

- it preserves a human control point (review, pacing tweaks, music swap, grading)
- it enables QC without rewatching raw footage
- it avoids the "AI rendered something, now I have to fight it" problem

### The value

- **Time savings:** 60 minutes raw becomes about 15 minutes timeline in about 20 minutes processing
- **Consistency:** the same rules apply across all footage, reducing subjective fatigue
- **Scalability:** process backlogs overnight; batch processing becomes compute-bound not attention-bound
- **Professional workflow:** output is a real timeline that can be reviewed and refined in Resolve

---

## What you get (outputs)

After a run you typically have:

- `analysis_output/scene_analysis_*.json` — scene boundaries, labels, scores, and decisions
- `ai_clips/{video_name}/...` — extracted clips (often speed-adjusted) ready for editing
- `timeline_davinci_resolve.fcpxml` — Resolve-importable timeline assembling teaser, intro, main, and outro

Optional:

- a rendered `output.mp4` (Resolve API automation)
- uploaded YouTube video (OAuth automation)

---

## Quick start

```bash
python run_pipeline.py --input /path/to/videos --config project_config.json