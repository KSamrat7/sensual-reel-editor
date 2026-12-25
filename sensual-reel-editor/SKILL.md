---
name: sensual-reel-editor
description: Plan, structure, and prompt moody, beat-synced Instagram Reels focusing on editorial sensuality, boudoir-style aesthetics, and confident movement for consenting adult women. Use when the user asks to edit aesthetic, romantic, glamour, or sensual short-form videos synced to music using an AI video editor, including camera tracking, stabilization, keyframed focal pans, beat cut-out transitions, and scene-themed editorial typography.
---

# Sensual Reel Editor

Direct and structure moody, editorial vertical reels (Instagram Reels, 9:16) for AI video editors. Treat the provided song as the dynamic pacing driver and map movement, lighting, focal framing, and scene-themed typography onto its energy curve while keeping framing tasteful, non-explicit, and aligned with Instagram's community guidelines.

## When to Use

- The user wants to edit boudoir, glamour, fashion, or sensual lifestyle footage into a 9:16 Instagram Reel.
- The user provides a song, audio file, BPM, or mood and wants smooth, phrase-synced cuts.
- The user asks for camera tracking, stabilization, keyframed focal pans, beat cut-out transitions, or scene-aware editorial captions and text overlays.
- The user wants a structured edit plan, beat-sheet, or copy-paste prompt for an AI video editor.

## Steps

### 1. Gather Dynamic Inputs
Identify what the user provided for this run. If the music or mood mode is missing, ask briefly before generating the full plan:

- **Audio Driver:** Song title, audio file, BPM, or key timestamps (intro, build-up, chorus/bass drop, outro).
- **Mood Mode:** Select one mode based on user intent:
  - **Soft & Intimate:** Slow, dreamy pacing, warm highlights, gentle dissolves.
  - **Editorial / Glamour:** Confident posing, crisp contrast, clean phrase-locked cuts.
  - **Bold / Moody:** Low-key lighting, silhouettes, deep shadows, bass-synced reveals.
- **Footage Pool:** Available clips (silhouettes, walking/turning movement, detail B-roll like fabric/jewelry/hair, eye-contact holds, and focal curves across face, waist, hips/glutes, chest, and thighs).
- **Target Specs:** Default to 20-35 seconds at 9:16 (1080x1920), 30fps (or 60fps for smooth slow-motion).
- **Compliance Scope:** All subjects must be consenting adults; framing must remain non-explicit for Instagram.

### 2. Map the Music Arc & Focal-Point Sequencing
Alternate establishing silhouettes with tight focal holds across four phases so the edit feels intentional and rhythmic rather than chaotic:

1. **Hook (0s - 2s):** Open on movement, a silhouette reveal, walking curve, or direct eye contact (face). Never fade in from black. Use slow `0.75x` speed with a smooth push-in.
2. **Build-Up (2s to Bass Drop):** Slow detail sweeps across waist, thighs, and back/shoulders synced to vocal phrasing or ambient risers. Use keyframed vertical pans (2-4 beats per clip) and soft `Luma Fade` transitions.
3. **Peak / Bass Drop:** Feature major focus shots on hips/glutes and chest paired with confident movement. Trigger beat-synced cut-out reveals or `0.2s` zoom-snaps landing 1-2 frames before the bass hit, holding 1.5-3 beats per shot so framing registers.
4. **Resolution / Outro (Last 3s - 5s):** Lingering gaze (face/eye contact) or slow turn away with a smooth pull-back (`120%` to `100%`) easing into a loopable final frame.

### 3. Apply Stabilization, Camera Tracking & Keyframed Motion
Stabilize handheld footage before applying any zoom or pan keyframes:

- **Stabilization:** Apply moderate warp/optical-flow stabilization (about `10%-15%` crop tolerance) so walking, turning, or breathing glides smoothly without warping the background.
- **Camera Tracking:** Lock the virtual camera center onto a single chosen anchor point per shot (`face`, `waist`, `hips/glutes`, `chest`, or `thighs`) with smooth damping (`ease-in-out`) so there is no micro-jitter.
- **Keyframed Push-In (Focus Emphasis):** Start at `100%` scale on a wider pose and keyframe to `118%-130%` centered on the target area using `cubic-in-out` easing over 2-4 beats.
- **Keyframed Vertical Pan Sweep:** Hold on a tight detail frame (such as thighs or waist) and pan smoothly along the Y-axis toward the chest or face (or vice versa) synced to a vocal swell or bass pad.

### 4. Apply Cut Timing, Beat Cut-Out Transitions & Restraint Rules
Prevent misaligned or cluttered edits by following an 80/20 cut hierarchy:

- **Timing Accuracy:** Place cuts `1-2 frames` (`0.03s-0.06s` at 30fps) before the beat transient so the incoming visual lands cleanly in the viewer's eye right as the bass hits.
- **Motion Matching:** Match movement direction across consecutive cuts (left-to-left, upward pan-to-upward push, silhouette-to-silhouette).
- **80/20 Cut Hierarchy:** Use clean frame-accurate hard cuts for ~80% of the timeline, reserving styled transitions exclusively for phase changes (1-3 total per 25-30s reel):
  - **Beat Cut-Out Transition (Peak / Bass Drop):** Isolate the subject silhouette via auto-masking/rotoscoping on the beat hit (or 1-2 frames early), pop the cutout over a slightly darkened or blurred previous frame, and snap the full background in `0.2s-0.35s` later.
  - **Cut-Out Fallback (if masking is unavailable):** Use a tight `0.2s` zoom-cut (`115%` to `100%` `ease-out`) paired with a brief `30%-40%` soft glow or exposure lift on the beat.
  - **Luma Fade (`0.35s-0.5s`):** For intros and mood shifts so warm highlights bleed gently into the next shot.
  - **Soft Film Burn (`0.3s-0.5s`, `Screen` blend mode at `50%-70%` opacity):** Subtle light leak between scenes or heading into the outro.
  - Avoid aggressive strobe flickers, harsh whip-pans, or drawn-out wipes.

### 5. Apply Color Grading & Scene-Themed Typography
- **Color Grading:** Warm golden highlights or cool moody blues depending on mood, lifted blacks, subtle film grain, slight halation/glow, and natural skin tones.
- **Font Pairing (Avoid Flat Subtitles):** Use a high-contrast editorial serif (*Playfair Display*, *Cormorant*, or *Didot*-style) paired with a thin lowercase sans-serif, generous tracking (`+6%` to `+10%`), and no boxed backgrounds or karaoke highlights.
- **Scene-Aware Caption Theming:** Match text color and subtle finish to the lighting of each specific shot rather than locking one look across the whole reel:
  - *High-contrast / bright scenes:* Dark charcoal (`#1A1A1A`) or crisp white with a soft drop shadow (`20%-35%` opacity, wide blur—never a heavy black outline).
  - *Low-key / moody / shadowed scenes:* Warm cream (`#F5EFE6`) or muted silver (`#EAEAEA`) with subtle outer glow/halation so letters sit inside the light.
  - *Color-accented scenes:* Pull a subtle accent tint from the scene (e.g., warm gold, cool steel blue, or muted crimson) for **one keyword only**, keeping the rest neutral.
- **Dynamic Placement & Safe-Zone Lock:** Place text in the negative space opposite the subject (rule of thirds—e.g., upper-left if the subject is framed right, or lower-middle when looking up) rather than repeating the same center spot on every clip. Keep all text inside the 9:16 safe zone: at least `~15%` from the top, `~22%` from the bottom (caption/audio bar), and `~12%` from the right edge (like/comment/share buttons).
- **Text Effects & Overlays (Used Intentionally):**
  - *Soft Glow / Halation:* Blends text seamlessly into moody backlighting or warm highlights.
  - *Mask Reveal (Swipe / Crop-In):* Reveals a line from behind an invisible horizontal line or moving body edge synced to camera motion.
  - *Behind-Subject Depth Overlay (when masking is supported):* Place one large anchor word at low opacity (`15%-25%`) behind the subject's silhouette on the opening frame or peak bass drop, paired with crisp smaller text in the foreground.
  - Avoid glitch or RGB shifts in soft/editorial scenes.
- **Animation Curves:** Animate with a `0.5s-0.7s` opacity dissolve plus `10px-14px` upward drift (`cubic-in-out`) or a gentle blur-to-sharp focus pull synced to vocal swells or bass pads. Hold opacity at `80%-85%`.

### 6. Generate Output Deliverables
Always provide three concise, actionable blocks:

1. **Beat-Synced Timeline Table:** Columns for `Timestamp / Beat`, `Phase`, `Focal Point & Tracking Anchor`, `Motion / Transition`, and `Lighting / Scene-Themed Text & Audio Cue`.
2. **AI Video Editor Prompt:** A single, copy-paste plain-English prompt covering 9:16 framing, stabilization, subject tracking anchors, `cubic-in-out` keyframe scales/pans, beat cut-out transitions (with fallback if masking is unavailable), color tone, scene-aware caption theming, dynamic negative-space placement, text effects/overlays, animation curves, and loop ending.
3. **Quick Polish Check:** 2-3 fast adjustments to verify before exporting (1-2 frame early beat alignment, smooth tracking with no background warp, safe-zone clearance, caption contrast against each scene, and Instagram guideline check).

## Gotchas

- Never hardcode a specific song, artist, or fixed BPM across runs; always recalibrate timestamps to the track provided in the current prompt.
- Always stabilize clips before applying `118%-130%` focal push-ins, or micro-shake will be amplified.
- Do not crop tightly on every single clip; alternate wider silhouettes with focal holds so the reel maintains visual rhythm.
- Never repeat the exact same center text placement across consecutive shots when negative space shifts.
- Keep all subjects strictly consenting adults and framing non-explicit so content complies with Instagram guidelines.
- Keep all text overlays inside the central 9:16 safe zone.
