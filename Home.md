```mermaid
graph TB
    subgraph Input
    RAW["📹 Raw Video - 60m plus"]
    end

    subgraph "Stage 1 AI Analysis"
    direction TB
    S1_1["Frame Sampling - 2s"] --> S1_2["ResNet-50 + CLIP"]
    S1_2 --> S1_3["Qwen2.5-VL Captioning"]
    S1_3 --> S1_4["LLM Classification - Score 1-10"]
    end

    subgraph "Stage 2 Transformation"
    direction TB
    S2_1["Scene Extraction"] --> S2_2{"Quality Filter"}
    S2_2 -- Interesting --> S2_3["1x Speed"]
    S2_2 -- Moderate --> S2_4["2x Speed"]
    S2_2 -- Boring --> S2_5["6x Speed or Drop"]
    end

    subgraph "Stage 3 Assembly"
    direction TB
    S3_1["Deduplication - pHash"] --> S3_2["Timeline Gen - FCPXML"]
    S3_2 --> S3_3["Auto-Teaser Creation"]
    S3_3 --> S3_4["Audio Mixing"]
    end

    subgraph Output
    RESOLVE["🎨 DaVinci Resolve Render"] --> YT["☁️ YouTube Upload"]
    end

    RAW --> S1_1
    S1_4 --> S2_1
    S2_3 & S2_4 & S2_5 --> S3_1
    S3_4 --> RESOLVE
```