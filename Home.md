Copilot said: # AI Video Editing Pipeline: long-form footage
AI Video Editing Pipeline: long-form footage to an editable DaVinci Resolve timeline (MIT)
Repo: https://github.com/mazsola2k/ai-video-editor
License: MIT

Why this project exists
The problem
Editing long-form footage is an attention tax. The expensive part is not transitions or effects. It is discovery:

you watch raw footage end-to-end
you identify the meaningful parts
you eliminate dead time and repetition
you establish pacing and structure
only then you polish in an NLE
A typical 60-minute recording routinely becomes 4 to 6 hours of manual editing. Multiply by a backlog of sessions and the workflow collapses: footage piles up, consistency drops, and content ships late or never.

The gap
The market has "AI reels in seconds," but most of those tools optimize the last mile (captions, reframing, templated edits). They usually assume the user has already done the upstream work: meaningful selection from raw footage.

The solution
This project implements an AI-assisted pipeline that converts raw video into an editable DaVinci Resolve timeline (FCPXML). It is intentionally not a black-box MP4 generator. Instead it produces auditable artifacts at every stage:

analysis JSON describing what the system saw and decided
extracted scene clips produced deterministically with FFmpeg
a compiled FCPXML timeline you can import, inspect, and finish in Resolve
optional rendering and upload automation
Why timeline output matters
A timeline is a professional handoff format:

it preserves a human control point (review, pacing tweaks, music swap, grading)
it enables QC without rewatching raw footage
it avoids the "AI rendered something, now I have to fight it" problem
The value
Time savings: 60 minutes raw becomes about 15 minutes timeline in about 20 minutes processing
Consistency: the same rules apply across all footage, reducing subjective fatigue
Scalability: process backlogs overnight; batch processing becomes compute-bound not attention-bound
Professional workflow: output is a real timeline that can be reviewed and refined in Resolve
What you get (outputs)
After a run you typically have:

analysis_output/scene_analysis_*.json — scene boundaries, labels, scores, and decisions
ai_clips/{video_name}/... — extracted clips (often speed-adjusted) ready for editing
timeline_davinci_resolve.fcpxml — Resolve-importable timeline assembling teaser, intro, main, and outro
Optional:

a rendered output.mp4 (Resolve API automation)
uploaded YouTube video (OAuth automation)
Quick start
bash
python run_pipeline.py --input /path/to/videos --config project_config.json
Then:

Import media (clips, intro/outro, music, watermark) into Resolve
Import timeline: File -> Import -> Timeline -> timeline_davinci_resolve.fcpxml
Optional: apply LUT automation
Optional: render and upload
Pipeline architecture (end-to-end)
Mermaid
flowchart TB
  RAW[Raw video files MOV MP4 MKV] --> ORCH[run_pipeline.py orchestrator]
  ORCH --> S1[Stage 1 analyze_advanced5.py]
  S1 --> JSON[(analysis_output scene_analysis JSON)]
  JSON --> S2[Stage 2 extract_scenes.py]
  S2 --> CLIPS[(ai_clips folder)]
  CLIPS --> S3[Stage 3 export_resolve.py]
  S3 --> FCP[(timeline_davinci_resolve fcpxml)]
  FCP --> RES[Resolve import and review]
  RES --> RENDER[render_youtube.py optional]
  RENDER --> MP4[(output mp4)]
  MP4 --> UP[upload_youtube.py optional]
  UP --> YT[YouTube video]
Modern engineering pattern: decisioning vs execution
A lot of "AI editing" attempts to let a model directly emit a final video. That is hard to debug and hard to iterate. This project treats editing as a systems pipeline:

Decisioning layer: models produce structured signals (scene boundaries, labels, scores)
Execution layer: deterministic tooling applies those decisions (FFmpeg extraction, XML timeline compilation)
This is the same philosophy used in production ML systems: models generate metadata; deterministic code produces a repeatable artifact.

Benefits:

reproducible runs (config plus deterministic execution)
inspectable decisions (JSON is the audit log)
partial reruns (change extraction or timeline rules without re-running analysis)
clear extension points (swap models or policies without rewriting the pipeline)
Stage 1: AI analysis (analyze_advanced5.py)
Goal
Convert raw footage into a compact, machine-readable description of:

scene boundaries and timestamps
semantic classification (intro, work, closing, etc.)
quality signals used for selection and pacing
optional duplicate detection and highlight extraction
Implementation signals (current design)
ResNet-50 feature extraction (robust visual representation)
Faster R-CNN object detection (helps separate "activity" from dead time)
optional semantic embeddings or captioning (when enabled)
Output
analysis_output/scene_analysis_*.json
This JSON is the contract that drives the rest of the pipeline.

Stage 2: clip extraction and compression (extract_scenes.py)
Goal
Turn analysis decisions into real media assets:

cut scenes into clips
apply speed transforms and audio normalization
optionally skip boring or excluded scenes
optionally export short highlight clips for teasers
Why FFmpeg
FFmpeg is fast, deterministic, and production-proven. It handles:

speed changes (video PTS transforms)
audio tempo chains
loudness normalization
GPU encoding via NVENC when available
Output
ai_clips/{video_name}/... (typically MKV)
Stage 3: timeline compilation (export_resolve.py)
Goal
Compile clips into a structured program:

teaser section (best moments up front)
intro clip (branding)
main content (deduped and speed-adjusted scenes)
outro clip (call to action)
layered audio (teaser music, background music with fades)
watermark and transforms (when configured)
Output
timeline_davinci_resolve.fcpxml
Inside the pipeline: artifacts and dataflow
Mermaid
flowchart LR
  V[Video input] --> FS[Frame sampling]
  FS --> SIG[Features and detections]
  SIG --> SD[Scene detection]
  SD --> LAB[Label and score]
  LAB --> J[(scene_analysis JSON)]
  J --> EX[Extract clips]
  EX --> C[(clips)]
  C --> TL[Compile timeline]
  TL --> X[(FCPXML)]
Scene classification and pacing policy
Long-form editing is mostly about pacing. The system maps scene quality into an action:

interesting -> keep 1x
moderate -> 2x
low -> 4x
boring -> 6x or exclude
skip -> remove
Mermaid
flowchart LR
  SC[Scene] --> Q[Score and label]
  Q --> P{Policy}
  P --> K1[Keep 1x]
  P --> K2[Speed 2x]
  P --> K3[Speed 4x]
  P --> K4[Speed 6x or exclude]
  P --> KS[Skip]
  K1 --> OUT[Timeline inputs]
  K2 --> OUT
  K3 --> OUT
  K4 --> OUT
  KS --> OUT
This is not summarization. It is consistent removal of low-value time while preserving coherence.

Timeline assembly (what gets built)
Mermaid
flowchart TB
  C[Extracted clips] --> SEL[Select and order]
  SEL --> STR[Program structure teaser intro main outro]
  STR --> AUD[Audio layers and fades]
  AUD --> FX[Optional watermark and transitions]
  FX --> OUT[(FCPXML timeline)]
Optional automation stages
Rendering (render_youtube.py)
Uses DaVinci Resolve API to render with production settings:

MP4 container
H.265 NVIDIA encoder (when available)
4K resolution
bitrate around 30 Mbps (configurable)
bash
python render_youtube.py --output /path/to/output.mp4
Upload (upload_youtube.py)
Uses YouTube Data API:

OAuth2 authentication (Brand Account support)
privacy modes (unlisted, public, private)
playlist assignment and metadata
thumbnail handling
bash
python upload_youtube.py --video /path/to/output.mp4 --title "Title" --privacy unlisted
Configuration (project_config.json)
Central config keeps pipeline behavior reproducible.

Example subset:

JSON
{
  "resolve": {
    "render_settings": {
      "format": "mp4",
      "codec": "H265_NVIDIA",
      "video_quality": 30000,
      "output_dir": "/home/mazsola/Videos"
    }
  },
  "youtube": {
    "default_privacy": "unlisted",
    "default_playlist_id": "PLxxxxxxxxxxxxxxxxxxxxxxxx",
    "category_id": "26"
  }
}
Typical workflow
1) Run pipeline (raw video to timeline)
bash
python run_pipeline.py --input /path/to/raw/videos --config project_config.json
2) Import into DaVinci Resolve
Import media first (clips, intro/outro, music, watermark)
Import timeline: File -> Import -> Timeline -> timeline_davinci_resolve.fcpxml
3) Optional LUT automation
bash
python apply_lut_resolve.py --config project_config.json
4) Optional render
bash
python render_youtube.py --output /path/to/output.mp4
5) Optional upload
bash
python upload_youtube.py --video /path/to/output.mp4 --title "Title" --privacy unlisted
Credentials and repository hygiene
If you use YouTube upload automation you will have local credentials. Keep them out of version control:

client_secrets.json (OAuth client secret from Google Cloud)
youtube_credentials.json (token cache generated after login)
Also keep generated artifacts out of git:

*.mp4, *.mov, *.mkv
.venv/, __pycache__/
Add them to .gitignore and store credentials privately.

Why this approach scales
The bottleneck in long-form editing is attention, not compute. This pipeline makes editing compute-bound by:

automating discovery (analysis stage)
applying consistent pacing rules (compression policy)
producing workflow-native outputs (Resolve timeline)
enabling partial reruns and iteration (artifact-driven design)
Where this can go next
This pipeline establishes clean extension points:

richer scoring policies and multi-speed mapping
cross-video dedupe across sessions
audio-aware scoring (speech and activity detection)
evaluation hooks (diff JSON decisions across runs; coverage and compression metrics)
lightweight review UI before timeline compilation
Repo: https://github.com/mazsola2k/ai-video-editor
License: MIT