---
name: sensual-reel-editor
description: Plan, structure, and prompt moody, beat-synced Instagram Reels focusing on editorial sensuality, boudoir-style aesthetics, and confident movement for consenting adult women. Use when the user asks to edit aesthetic, romantic, glamour, or sensual short-form videos synced to music using an AI video editor, including camera tracking, stabilization, keyframed focal pans, tease-and-reveal pacing, micro-slow-motion, breathing zoom, curve speed judgment, beat cut-out transitions, transition and tracking judgment, beat-density and beat-type clip matching, apex alignment, and scene-themed editorial typography.
---

# Sensual Reel Editor

Direct and structure moody, editorial vertical reels (9:16) for AI video editors. Treat the provided song and story as the dynamic driver and map movement, lighting, focal framing, and scene-themed typography onto the track's exact beat density, beat types, and energy curve while keeping framing tasteful, non-explicit, and tailored to the target platform.

## When to Use

- The user wants to edit boudoir, glamour, fashion, or sensual lifestyle footage into a 9:16 vertical reel.
- The user provides a song, audio file, BPM, or mood and wants smooth, phrase-synced or beat-density-matched cuts.
- The user asks for camera tracking, stabilization, keyframed focal pans, tease-and-reveal pacing, micro-slow-motion, breathing zoom, curve speed velocity ramps, beat cut-out transitions, clip-to-beat matching, or scene-aware editorial captions and text overlays.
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
- **Compliance Scope:** All subjects must be consenting adults; maintain tasteful adult boudoir framing tailored to the target platform (non-explicit for Instagram).

### 2. Classify Beat Density, Beat Types & Map Clips via Apex Alignment
Do not assume every song starts slow and builds to a drop. Use a three-part decision tree:

#### A. Beat-Density Classification (Clip Duration)
- **Rapid / Staccato Beats (`0.2s-0.45s` apart):** Assign only `H` or tight `M` micro-action flashes trimmed right on the movement peak. Avoid dropping a slow establishing shot here.
- **Medium / Groove Beats (`0.45s-0.85s` apart):** Assign `M` single-action continuous motion (stride, hair flip, shoulder turn, waist/curve pan).
- **Slow / Sustained Beats (`0.85s-2.0s+` apart):** Assign `L` stillness, silhouettes, or slow-motion pans (`0.6x-0.75x` speed).

#### B. Beat-Type to Clip-Role Mapping Matrix
| Beat Type | Musical Cue | Assigned Clip Role |
| :--- | :--- | :--- |
| **`VOC` (Vocal Swell / Pad)** | Singing, breathy intro, or rising synth | Silhouette reveal, slow walk-in, mirror gaze, or lingering eye contact. |
| **`B1` (Downbeat / Bar Start)** | Strong "1" of a 4-beat bar | Posture shift, angle reset, or starting a smooth vertical pan (waistline to shoulders/face, or lower-frame sweep). |
| **`PERC` (Snare / Clap / Hi-Hat Roll)** | Sharp, rapid rhythmic clicks or rolls | Tight `0.2s-0.45s` detail flashes: fabric adjustment, hair flip, hip sway, collarbone/neckline glance, or stride mid-motion. |
| **`STOP` (Silence / Beat Cutout)** | Brief `0.2s-0.5s` audio cutout before a hit | Freeze-frame or `0.5x` slowed breathing moment holding tension right before the drop. |
| **`DROP` (Bass Drop / 808 Hit)** | Heavy low-end boom or beat switch | Highest-impact `H` hero clips: rear-angle silhouette reveal, close-up curve framing, beat cut-out pop, or confident turn hitting eye contact. |

#### C. Tease & Reveal Pacing Curve
Layer tension-and-release across major beat drops so pacing feels deliberate:
1. **Tease (`VOC` / `B1` / `PERC`):** Hold slightly off-frame or in silhouette—a slow turn, neckline/collarbone framing, low-key shadow play sliding across the waistline, or a brief `0.3s` glance.
2. **Hold Tension (`STOP`):** Freeze or slow to `0.5x` on a breath, lingering eye contact, or subtle posture shift during the beat cutout.
3. **Reveal (`DROP`):** Land the hero clip (close-up curve framing, rear-angle silhouette, or confident full pose reveal) `1-2 frames` early with a clean Beat Cut-Out or smooth zoom-snap (`115%` -> `100%`).

**Hero-Save & Anti-Repeat Rule:** Save the strongest `H` hero reveals for `DROP` and accented `B1` beats. Avoid placing the same focal angle back-to-back on consecutive beats; alternate between lingering eye contact, hip/waistline tracking, rear-angle silhouette, collarbone/neckline framing, and stride/movement shots unless a `PERC` roll builds toward a single reveal.

#### D. Apex-Alignment Backward Trimming
1. Identify the target beat timestamp (minus `1-2 frames` / `0.03s-0.06s` at 30fps).
2. Identify the clip's **action apex** (eye contact locking in, hair turn completing, pose reveal hitting, footstep landing).
3. Trim **backward** from that apex so it starts on the previous beat and the apex lands directly on the target beat.

### 3. Transition & Tracking Judgment Engine (Clip A -> Cut -> Clip B)
Evaluate every cut using these three gates before picking from the toolkit:

1. **Context Gate (Why are we cutting here?):**
   - *Same scene / continuous action:* Use a **Hard Cut** (1-2 frames early).
   - *Same mood / new angle:* Use a **J-Cut / L-Cut** or subtle **Pull In / Out**.
   - *New scene / lighting / outfit:* Use a **Bridge Transition** (*Luma Fade*, *Blur In / Out*, *Glare Sweep*, or *Film Burn*).
   - *Phase shift (Intro -> Drop / Peak Reveal):* Use one **Hero Impact Transition** (*Beat Cut-Out*, *2-frame soft White Flash*, or *Chromatic Aberration Pulse at 20%*).
2. **Vector & Light Match Gate:**
   - Match outgoing movement direction of Clip A to incoming direction of Clip B before using a *Pull In / Out*.
   - Use *Luma Fade* or *Glare Sweep* only when Clip A and Clip B share strong highlights or clear dark-to-light contrast.
   - Avoid slow transitions (`0.3s+` *Blur*, *Luma Fade*, *Film Burn*) on rapid `PERC` beats (`0.2s-0.45s`).
3. **Camera Tracking Gate:**
   - *Track:* Handheld clips, off-center movement, or `118%-130%` digital punch-ins (lock to 1 anchor per shot).
   - *Keyframed Pan:* Intentional travel between two focal areas (`cubic-in-out`).
   - *Skip:* Tripod-locked static shots and rapid `PERC` flashes under `0.5s`.

### 4. Apply Stabilization, Camera Tracking, Micro-Slow-Mo, Breathing Zoom & Curve Speed
Stabilize handheld footage *before* applying any zoom, slow-motion, curve speed, or pan keyframes:
- **Stabilization:** Moderate warp/optical-flow stabilization (`10%-15%` crop tolerance).
- **Camera Tracking (when qualified by Gate 3):** Lock the virtual camera center onto one editorial anchor per shot (e.g., *eye-line/face*, *hip/waistline*, *collarbone/neckline*, or *rear-angle silhouette*) with smooth damping (`ease-in-out`).
- **Micro-Slow-Mo on Reveals:** Drop hero clips to **`0.6x-0.75x` speed** (using optical flow for 30fps sources, or native 60fps) right as a turn, curve reveal, or gaze hits the frame so the viewer can linger on the motion.
- **Breathing Zoom (`100%` -> `108%` -> `100%`):** On held `VOC` or `L` shots, apply a slow `cubic-in-out` push-in/pull-back synced to the beat swell so static posing feels alive and intimate.
- **Keyframed Push-In:** Scale `100%` -> `118%-130%` centered on the target anchor (`cubic-in-out` over 2-4 beats).
- **Keyframed Vertical Pan Sweep:** Pan smoothly along the Y-axis toward the shoulders or face (or vice versa) synced to a vocal swell or bass pad.

#### Curve Speed Judgment Gate (Use Selectively — ~20%-30% of Clips)
Default to flat playback (`0.6x-1.0x`). Apply a velocity curve only when **all three gates** pass:
1. **Motion-Eligibility Gate:** The clip contains clear physical travel (turn, stride, hair flip, fabric movement, posture shift). Skip on stillness, breathing, blinking, or lingering eye contact.
2. **Footage-Quality Gate:** Use deep dips (`0.4x-0.55x`) only on clean 60fps+ footage. On 30fps or dim low-light clips, cap slow-mo dips at `0.6x-0.7x` with optical flow to avoid ghosting or warped skin edges.
3. **Tease & Reveal Shape Gate:**
   - **Flash In (`2.5x-3.5x` -> `0.6x-0.75x`, `cubic-out`):** Entering a `DROP` hero reveal so motion snaps on the beat and settles slowly into the frame.
   - **Flash Out (`0.8x` -> `2.5x-3.5x`, `cubic-in`):** Exiting a Tease clip to accelerate momentum into the cut.
   - **Bullet / Hero (`2.0x` -> `0.45x-0.6x` -> `2.0x`):** Max **1 per reel** on the peak `DROP` reveal apex.
   - **Montage (`1.3x` -> `0.7x` -> `1.3x`):** Optional gentle wave on 2-4 beat medium-groove walking or swaying shots.
   - **Skip (Flat Speed):** All `VOC` eye-contact holds, `STOP` freezes, and rapid `PERC` flashes under `0.5s`.

### 5. Apply Cut Timing & Editorial Transitions Toolkit
- **Timing Accuracy:** Place cuts `1-2 frames` before the beat transient.
- **Motion Matching:** Match movement direction across consecutive cuts.
- **80/20 Cut Hierarchy:** Clean hard cuts for ~80% of the timeline; **1-3 styled transitions** total per 25-30s reel selected via the Judgment Engine:
  - **Beat Cut-Out Transition (`DROP` / Peak Reveal):** Auto-mask/rotoscope subject silhouette on the beat hit over a darkened/blurred previous frame, snapping the full background in `0.2s-0.35s` later.
  - **Luma Fade (`0.35s-0.5s`, `VOC` / Mood Shifts):** Warm highlights bleed gently into the next shot.
  - **Blur In / Out (`0.3s`, `VOC` / Intro -> Verse):** Keyframed blur (`0%` -> `60%` out, `60%` -> `0%` in) or feathered lens-blur transition.
  - **J-Cut / L-Cut (Storytelling / Loops):** Incoming ambient audio (breath, footsteps, fabric) leads `0.3s-0.5s` before the video cut (**J-Cut**), or outgoing audio trails smoothly (**L-Cut**).
  - **Pull In / Pull Out (`0.25s-0.35s`, `B1` / Pose Resets):** Keyframe scale `100%` -> `115%` (`ease-in`) out of Clip A and `85%` -> `100%` (`ease-out`) into Clip B with subtle motion blur.
  - **Glare / Lens Flare Sweep (`0.25s-0.35s`, Lighting/Outfit Shifts):** Horizontal light glare (`Screen` or `Add` blend mode) peaking on the cut frame.
  - **Soft Film Burn (`0.3s-0.5s`, `Screen` blend mode at `50%-70%` opacity):** Subtle warm light leak between scenes or heading into the outro.
  - **2-Frame Soft White Flash (`PERC` / `DROP` Reset):** Pure white flash at `70%-90%` opacity for `2 frames` (`~0.06s` at 30fps) directly on the cut.
  - **Chromatic Aberration Pulse (`Bold / Moody` Bass Swells):** Subtle red/blue edge fringing at `~20%` intensity for `0.2s-0.3s`.
  - Avoid aggressive strobe flickers, harsh whip-pans, heavy RGB glitches, or 3D spins in soft/editorial scenes.

### 6. Apply Intimate Low-Light Skin Finishing, Film Grain Rules & Scene-Themed Typography
#### Intimate / Low-Light Finishing Preset
- **Light Denoise First:** Smooth out dim bedroom, warm lamp, or neon sensor grain *before* grading.
- **Lifted Shadows & Warm Highlights:** Lift blacks slightly so silhouettes retain curve detail; keep highlights warm and creamy (or cool moody blues depending on mood).
- **Soft Halation / Glow:** Subtle bloom on skin highlights, backlit hair, and practical light edges.
- **Sharpen Cap:** Cap **Sharpen at `+10% to +15%`** so skin texture stays natural and flattering rather than crunchy.
- **Editorial Prompt Vocabulary:** Keep AI video editor prompts strictly editorial and descriptive—use *close-up curve framing*, *rear-angle silhouette*, *hip/waistline tracking*, *collarbone/neckline framing*, *lingering eye contact*, and *low-key shadow play*—to preserve clarity and avoid tripping editor safety filters.

#### Film Grain Usage Rules (Optional — Do Not Apply by Default)
Treat film grain as a problem-solver or deliberate vintage choice, never as a default on every reel:
- **When to Use (at `5%-12%` opacity on a single top-level overlay):**
  - Low-light or shadow-heavy scenes showing visible color banding/blocky gradients.
  - Mixed-source edits combining crisp clips with softer `0.6x` slow-mo or `120%+` zoomed-in shots to unify texture.
  - Overly sharp, clinical phone footage where skin needs subtle softening.
  - Explicitly requested vintage, 35mm, or analog *Bold / Moody* aesthetics.
- **When to Skip (0% grain):**
  - Clean, well-lit *Editorial / Glamour* footage aiming for a crisp modern look.
  - Clips that already carry heavy natural low-light sensor noise (adding grain compounds muddiness).
  - High-key/minimalist bright scenes where cleanliness is the main appeal.
- **Placement Rule:** When used, apply grain on one **top-level adjustment layer** spanning the timeline—never per-clip—so grain density stays uniform through cuts and velocity ramps.

#### Scene-Themed Typography
- **Font Pairing:** High-contrast editorial serif (*Playfair Display*, *Cormorant*, or *Didot*-style) paired with a thin lowercase sans-serif, `+6% to +10%` tracking, no boxed backgrounds.
- **Scene-Aware Caption Theming:**
  - *High-contrast / bright scenes:* Dark charcoal (`#1A1A1A`) or crisp white with a soft drop shadow (`20%-35%` opacity, wide blur).
  - *Low-key / moody / shadowed scenes:* Warm cream (`#F5EFE6`) or muted silver (`#EAEAEA`) with subtle outer glow/halation.
  - *Color-accented scenes:* Pull one accent tint from the scene for one keyword only.
- **Dynamic Placement & Safe-Zone Lock:** Place text in negative space opposite the subject (`~15%` from top, `~22%` from bottom, `~12%` from right edge).
- **Text Effects & Animations:** Soft glow/halation, mask reveal synced to camera motion, or behind-subject depth overlay (`15%-25%` opacity anchor word). Animate with `0.5s-0.7s` opacity dissolve + `10px-14px` upward drift (`cubic-in-out`). Hold opacity at `80%-85%`.

### 7. AI-Editor Fallback Matrix
- **No subject masking / rotoscoping:** Swap *Beat Cut-Out* for a tight `0.2s` zoom-cut (`115%` -> `100%` `ease-out`) + `30%-40%` soft exposure lift; swap behind-subject text for clean negative-space foreground text.
- **No camera tracking:** Use a gentle keyframed position pan (`cubic-in-out`) plus `105%-115%` slight scale-in so the focal point stays centered without black edges.
- **No HSL color wheels:** Use warm highlight tint + slightly cooled shadow tint (`Temperature` / `Tint` offset).
- **No custom `cubic-in-out` bezier curves or velocity graphs:** Use the editor's native `Ease In/Out` or `Smooth` interpolation, or stepped flat speeds (`0.65x-1.0x`).

### 8. Audio Mix & Export Specs
- **Audio Mix:** Keep the music bed peaking around `-6 dB to -8 dB`. Tuck risers/whooshes at `-10 dB to -12 dB`. Duck music smoothly during breath or ambient moments rather than abruptly muting.
- **Export Guardrails:** `1080x1920` (9:16), `30fps` (or `60fps` only when heavy slow-mo is present), `H.264`, `~15-20 Mbps` bitrate, and no double-sharpening on export.

### 9. Generate Output Deliverables
1. **Beat-Synced Timeline Table:** `Timestamp / Beat Density`, `Beat Type (VOC/B1/PERC/STOP/DROP)`, `Tease / Hold / Reveal Role`, `Clip Tag (L/M/H) & Apex Alignment`, `Tracking Gate / Anchor`, `Speed / Curve Gate`, `Transition (with Gate Reason)`, and `Lighting / Scene-Themed Text & Audio Cue`.
2. **AI Video Editor Prompt:** One copy-paste plain-English prompt using clean editorial cinematography terminology and covering 9:16 framing, tease-and-reveal pacing, beat-density matching, apex alignment, stabilization, tracking anchors, `0.6x-0.75x` micro-slow-mo, breathing zoom, curve speed ramps (where qualified), transitions (with fallbacks), intimate low-light skin finishing, conditional film grain (only if qualified), scene-aware typography, audio mix, and loop ending.
3. **Quick Polish Check:** 2-3 fast adjustments (1-2 frame early beat alignment, apex landing on beat, smooth tracking with no background warp, curve speed limited to ~20%-30% of clips, sharpen capped at `+10%-15%`, grain applied only if needed on a single top-level layer, safe-zone clearance, and platform compliance check).
4. **3-Line Publishing Pack:**
   - **Grid Cover Frame:** Best timestamp/frame to pick so it crops cleanly on the profile grid.
   - **Caption:** 1-line caption matching the reel's mood.
   - **Hashtags:** 3-5 focused niche tags.
