---
name: sensual-reel-editor
description: Plan, structure, and prompt moody, beat-synced Instagram Reels focusing on editorial sensuality, boudoir-style aesthetics, and confident movement for consenting adult women. Use when the user asks to edit aesthetic, romantic, glamour, or sensual short-form videos synced to music using an AI video editor, including camera tracking, stabilization, keyframed focal pans, beat cut-out transitions, beat-density and beat-type clip matching, apex alignment, and scene-themed editorial typography.
---

# Sensual Reel Editor

Direct and structure moody, editorial vertical reels (Instagram Reels, 9:16) for AI video editors. Treat the provided song and story as the dynamic driver and map movement, lighting, focal framing, and scene-themed typography onto the track's exact beat density, beat types, and energy curve while keeping framing tasteful, non-explicit, and aligned with Instagram's community guidelines.

## When to Use

- The user wants to edit boudoir, glamour, fashion, or sensual lifestyle footage into a 9:16 Instagram Reel.
- The user provides a song, audio file, BPM, or mood and wants smooth, phrase-synced or beat-density-matched cuts.
- The user asks for camera tracking, stabilization, keyframed focal pans, beat cut-out transitions, clip-to-beat matching, or scene-aware editorial captions and text overlays.
- The user wants a structured edit plan, beat-sheet, or copy-paste prompt for an AI video editor.

## Steps

### 1. Understand the Story & Dynamic Inputs
Gather inputs naturally from however the user describes the edit—do not force a rigid form. If the music or mood mode is missing, ask briefly before generating the full plan:

- **Audio Driver:** Song title, audio file, BPM, or key timestamps (note whether the track starts slow, starts rapid/staccato, or stays mid-tempo).
- **Mood Mode:**
  - **Soft & Intimate:** Slow, dreamy pacing, warm highlights, gentle dissolves.
  - **Editorial / Glamour:** Confident posing, crisp contrast, clean phrase-locked cuts.
  - **Bold / Moody:** Low-key lighting, silhouettes, deep shadows, bass-synced reveals.
- **Footage Pool:** Available clips (tagged informally by motion level `L`/`M`/`H` and action apex timestamp when available).
- **Target Specs:** Default to 20-35 seconds at 9:16 (`1080x1920`), `30fps` (or `60fps` for smooth slow-motion).
- **Compliance Scope:** All subjects must be consenting adults; framing must remain non-explicit for Instagram.

### 2. Classify Beat Density, Beat Types & Map Clips via Apex Alignment
Do not assume every song starts slow and builds to a drop. Use a three-part decision tree:

#### A. Beat-Density Classification (Clip Duration)
- **Rapid / Staccato Beats (`0.2s-0.45s` apart):** Assign only `H` or tight `M` micro-action flashes trimmed right on the movement peak. Never drop a slow establishing shot here.
- **Medium / Groove Beats (`0.45s-0.85s` apart):** Assign `M` single-action continuous motion (stride, hair flip, shoulder turn, waist/thigh pan).
- **Slow / Sustained Beats (`0.85s-2.0s+` apart):** Assign `L` stillness, silhouettes, or slow-motion pans (`0.7x-0.8x` speed).

#### B. Beat-Type to Clip-Role Mapping Matrix
| Beat Type | Musical Cue | Assigned Clip Role |
| :--- | :--- | :--- |
| **`VOC` (Vocal Swell / Pad)** | Singing, breathy intro, or rising synth | Silhouette reveal, slow walk-in, mirror gaze, or eye contact (`face`). |
| **`B1` (Downbeat / Bar Start)** | Strong "1" of a 4-beat bar | Posture shift, angle reset, or starting a smooth vertical pan (`waist` -> `chest`, or `thighs` -> `waist`). |
| **`PERC` (Snare / Clap / Hi-Hat Roll)** | Sharp, rapid rhythmic clicks or rolls | Tight `0.2s-0.45s` detail flashes: fabric adjustment, hair flip, hip sway, neckline/chest glance, or thigh stride mid-motion. |
| **`STOP` (Silence / Beat Cutout)** | Brief `0.2s-0.5s` audio cutout before a hit | Freeze-frame or slowed breathing moment holding tension right before the drop. |
| **`DROP` (Bass Drop / 808 Hit)** | Heavy low-end boom or beat switch | Highest-impact `H` hero clips: primary `hips/glutes` or `chest` reveal, beat cut-out pop, or confident turn hitting eye contact. |

**Hero-Save & Anti-Repeat Rule:** Save the strongest `H` focal reveals (`hips/glutes`, `chest`) for `DROP` and accented `B1` beats. Avoid placing the same focal angle back-to-back on consecutive beats; alternate (`face` -> `waist` -> `hips/glutes` -> `chest` -> `thighs`) unless a `PERC` roll builds toward a single reveal.

#### C. Apex-Alignment Backward Trimming
1. Identify the target beat timestamp (minus `1-2 frames` / `0.03s-0.06s` at 30fps).
2. Identify the clip's **action apex** (eye contact locking in, hair turn completing, hip/glute or chest reveal hitting, footstep landing).
3. Trim **backward** from that apex so it starts on the previous beat and the apex lands directly on the target beat.

### 3. Apply Stabilization, Camera Tracking & Keyframed Motion
Stabilize handheld footage before applying any zoom or pan keyframes:
- **Stabilization:** Moderate warp/optical-flow stabilization (`10%-15%` crop tolerance).
- **Camera Tracking:** Lock the virtual camera center onto one anchor point per shot (`face`, `waist`, `hips/glutes`, `chest`, or `thighs`) with smooth damping (`ease-in-out`).
- **Keyframed Push-In:** Scale `100%` -> `118%-130%` centered on the target area (`cubic-in-out` over 2-4 beats).
- **Keyframed Vertical Pan Sweep:** Pan smoothly along the Y-axis toward the chest or face (or vice versa) synced to a vocal swell or bass pad.

### 4. Apply Cut Timing, Beat Cut-Out Transitions & Restraint Rules
- **Timing Accuracy:** Place cuts `1-2 frames` before the beat transient.
- **Motion Matching:** Match movement direction across consecutive cuts.
- **80/20 Cut Hierarchy:** Clean hard cuts for ~80% of the timeline; **1-3 styled transitions** total per 25-30s reel:
  - **Beat Cut-Out Transition (Peak / Bass Drop):** Auto-mask/rotoscope subject silhouette on the beat hit over a darkened/blurred previous frame, snapping the full background in `0.2s-0.35s` later.
  - **Luma Fade (`0.35s-0.5s`):** Intros and mood shifts so warm highlights bleed gently into the next shot.
  - **Soft Film Burn (`0.3s-0.5s`, `Screen` blend mode at `50%-70%` opacity):** Subtle light leak between scenes or heading into the outro.

### 5. Apply Color Grading & Scene-Themed Typography
- **Color Grading:** Warm golden highlights or cool moody blues depending on mood, lifted blacks, subtle film grain, slight halation/glow, and natural skin tones. Cap Sharpen at `+20%` on sharp phone footage.
- **Font Pairing:** High-contrast editorial serif (*Playfair Display*, *Cormorant*, or *Didot*-style) paired with a thin lowercase sans-serif, `+6% to +10%` tracking, no boxed backgrounds.
- **Scene-Aware Caption Theming:**
  - *High-contrast / bright scenes:* Dark charcoal (`#1A1A1A`) or crisp white with a soft drop shadow (`20%-35%` opacity, wide blur).
  - *Low-key / moody / shadowed scenes:* Warm cream (`#F5EFE6`) or muted silver (`#EAEAEA`) with subtle outer glow/halation.
  - *Color-accented scenes:* Pull one accent tint from the scene for one keyword only.
- **Dynamic Placement & Safe-Zone Lock:** Place text in negative space opposite the subject (`~15%` from top, `~22%` from bottom, `~12%` from right edge).
- **Text Effects & Animations:** Soft glow/halation, mask reveal synced to camera motion, or behind-subject depth overlay (`15%-25%` opacity anchor word). Animate with `0.5s-0.7s` opacity dissolve + `10px-14px` upward drift (`cubic-in-out`). Hold opacity at `80%-85%`.

### 6. AI-Editor Fallback Matrix
- **No subject masking / rotoscoping:** Swap *Beat Cut-Out* for a tight `0.2s` zoom-cut (`115%` -> `100%` `ease-out`) + `30%-40%` soft exposure lift; swap behind-subject text for clean negative-space foreground text.
- **No HSL color wheels:** Use warm highlight tint + slightly cooled shadow tint (`Temperature` / `Tint` offset).
- **No custom `cubic-in-out` bezier curves:** Use the editor's native `Ease In/Out` or `Smooth` interpolation.

### 7. Audio Mix & Export Specs
- **Audio Mix:** Keep the music bed peaking around `-6 dB to -8 dB`. Tuck risers/whooshes at `-10 dB to -12 dB`. Duck music smoothly during breath or ambient moments rather than abruptly muting.
- **Instagram Export Guardrails:** `1080x1920` (9:16), `30fps` (or `60fps` only when heavy slow-mo is present), `H.264`, `~15-20 Mbps` bitrate, and no double-sharpening on export.

### 8. Generate Output Deliverables
1. **Beat-Synced Timeline Table:** `Timestamp / Beat Density`, `Beat Type`, `Clip Tag (L/M/H) & Apex Alignment`, `Focal Point & Tracking Anchor`, `Motion / Transition`, and `Lighting / Scene-Themed Text & Audio Cue`.
2. **AI Video Editor Prompt:** One copy-paste plain-English prompt covering 9:16 framing, beat-density matching, apex alignment, stabilization, tracking anchors, transitions (with fallbacks), color grading, scene-aware typography, audio mix, and loop ending.
3. **Quick Polish Check:** 2-3 fast adjustments (1-2 frame early beat alignment, apex landing on beat, smooth tracking with no background warp, safe-zone clearance, Instagram guideline check).
4. **3-Line Publishing Pack:**
   - **Grid Cover Frame:** Best timestamp/frame to pick so it crops cleanly on the profile grid.
   - **IG Caption:** 1-line caption matching the reel's mood.
   - **Hashtags:** 3-5 focused niche tags.
