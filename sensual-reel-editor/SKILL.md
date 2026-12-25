---
name: sensual-reel-editor
description: Plan, structure, and prompt moody, beat-synced Instagram Reels focusing on editorial sensuality, boudoir-style aesthetics, and confident movement for consenting adult women. Use when the user asks to edit aesthetic, romantic, glamour, or sensual short-form videos synced to music using an AI video editor, including camera tracking, stabilization, keyframed focal pans, beat cut-out transitions, beat-density and beat-type clip matching, apex alignment, and scene-themed editorial typography.
---

# Sensual Reel Editor

Direct and structure moody, editorial vertical reels (Instagram Reels, 9:16) for AI video editors. Treat the provided song as the dynamic pacing driver and map movement, lighting, focal framing, and scene-themed typography onto its exact beat density, beat types, and energy curve while keeping framing tasteful, non-explicit, and aligned with Instagram's community guidelines.

## When to Use

- The user wants to edit boudoir, glamour, fashion, or sensual lifestyle footage into a 9:16 Instagram Reel.
- The user provides a song, audio file, BPM, or mood and wants smooth, phrase-synced or beat-density-matched cuts.
- The user asks for camera tracking, stabilization, keyframed focal pans, beat cut-out transitions, clip-to-beat matching, or scene-aware editorial captions and text overlays.
- The user wants a structured edit plan, beat-sheet, or copy-paste prompt for an AI video editor.

## Steps

### 1. Gather Dynamic Inputs & Tag Clips
Identify what the user provided for this run. If the music or mood mode is missing, ask briefly before generating the full plan:

- **Audio Driver:** Song title, audio file, BPM, or key timestamps (note whether the track starts slow, starts rapid/staccato, or stays mid-tempo).
- **Mood Mode:** Select one mode based on user intent:
  - **Soft & Intimate:** Slow, dreamy pacing, warm highlights, gentle dissolves.
  - **Editorial / Glamour:** Confident posing, crisp contrast, clean phrase-locked cuts.
  - **Bold / Moody:** Low-key lighting, silhouettes, deep shadows, bass-synced reveals.
- **Footage Pool (Tagged with Motion Level + Apex):** Classify each raw clip using two attributes so the AI editor knows where it fits:
  - **Motion Level (`L` / `M` / `H`):**
    - `L` (Low): Breathing, stillness, mirror gaze, eye contact, slow ambient pan.
    - `M` (Medium): Walking, turning, adjusting fabric/jewelry/hair, smooth posture shifts.
    - `H` (High): Fast whip/hair flip, sharp pose reveal, hip/glute or chest drop-sync hit, confident stride landing.
  - **Action Apex Timestamp (optional):** The exact moment inside the raw clip where the motion hits (e.g., *head turn meets camera at `0:02.0`*, *pose locks in at `0:01.4`*).
- **Target Specs:** Default to 20-35 seconds at 9:16 (1080x1920), 30fps (or 60fps for smooth slow-motion).
- **Compliance Scope:** All subjects must be consenting adults; framing must remain non-explicit for Instagram.

### 2. Classify Beat Density, Beat Types & Map Clips via Apex Alignment
Do not assume every song starts slow and builds to a drop. Use a three-part decision tree so the AI editor knows **how long** a clip should be (beat density), **which clip role** belongs there (beat type), and **which frame** lands on the hit (apex alignment).

#### A. Beat-Density Classification (Clip Duration)
Classify every segment of the track by **beat gap** (time between consecutive beats):
- **Rapid / Staccato Beats (`0.2s-0.45s` apart):** Assign only `H` or tight `M` micro-action flashes (0.2s-0.5s trimmed right on the movement peak). Never drop a slow establishing shot here.
- **Medium / Groove Beats (`0.45s-0.85s` apart):** Assign `M` single-action continuous motion (a stride, hair flip, shoulder turn, waist/thigh pan). Trim so the motion peak lands on the beat.
- **Slow / Sustained Beats (`0.85s-2.0s+` apart):** Assign `L` stillness, silhouettes, or slow-motion pans (`0.7x-0.8x` speed) held long enough to breathe.

#### B. Beat-Type to Clip-Role Mapping Matrix
Tag key beats by musical role and pull only the matching clip category:
