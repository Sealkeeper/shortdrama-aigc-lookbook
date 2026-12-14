# Short-Drama AIGC Character Consistency Bible & I2V Production SOP

**Format:** 9:16 Vertical Narrative Drama (1080×1920 master target)  
**Visual Aesthetic:** North American Prestige Corporate Thriller (*Succession* / *Billions* 35mm anamorphic color science)  
**Primary Keyframe Engine:** Nano Banana (Reference-Anchored Identity Locking)  
**Downstream Motion Targets:** Kling, Runway Gen-4, Seedance, Hailuo I2V (Start-Frame / Start+End Frame workflows)

---

## 1. Canonical Character Identity Lock (`CHAR_ELENA_VANCE_V1`)

To prevent identity drift across 60–100 episode vertical dramas, every character is decomposed into **Immutable Identity Tokens**, **Signature Continuity Micro-Props**, and **Modular Wardrobe Layers**.

### 1.1 Immutable Identity Anchor String (Reusable Core)

```text
Late 20s Caucasian woman (Elena Vance), sharp emerald-green eyes, sculpted high cheekbones,
subtle natural skin texture with realistic pores, sleek dark-brown hair pulled back into a
tight neat center-parted low bun, small classic pearl stud earrings
```

### 1.2 Signature Continuity Micro-Props (Objective QA Anchors)

Human reviewers and directors immediately notice continuity breaks in jewelry and lapels. We embed two small, high-contrast geometric anchors that act as visual checksums on every shot:

1. **Left-Lapel Hero Prop:** `small brushed-gold hollow triangular geometric lapel pin on her left blazer lapel`
2. **Ear Anchor:** `small classic white pearl stud earrings`

### 1.3 Wardrobe Layering Protocol

- **Base Layer (Shots 01, 03, 04):** `tailored charcoal wool blazer over a crisp ivory silk blouse`
- **Weather / Exterior Delta (Shot 02):** `unbuttoned rain-dampened dark slate-black tailored trench coat layered OVER the charcoal wool blazer so the inner blazer lapel and brushed-gold hollow triangular pin remain clearly visible`
- **Rule:** Never omit the base-layer tokens when adding an outer coat or switching camera angle; otherwise diffusion models hallucinate different inner necklines or erase the signature lapel pin.

---

## 2. Master Negative Prompt Lexicon

Apply this standardized exclusion block to prevent typical AIGC short-drama failure modes (plastic skin, garbled English folder text, extra fingers, and horizontal cropping):

```text
NO readable text, NO subtitles, NO logos, NO watermarks, NO film borders, NO split screen,
NO garbled letters on documents or props, NO plastic airbrushed skin, NO CGI/3D render gloss,
NO anime or illustration styling, NO extra fingers, NO fused knuckles, NO asymmetrical eyes,
NO altered hair color or loose bangs, NO missing lapel pin, NO distorted background pedestrians
```

---

## 3. Vertical 9:16 Lens & Framing Grammar

Vertical 9:16 cinema compresses horizontal negative space and amplifies vertical headroom. Choosing the right simulated focal length prevents uncanny distortion and keeps subtitles/UI overlays clear of faces (keeping key eyes in the upper-middle 35%–52% vertical safe band):

| Shot Type | Simulated Lens | Camera Distance | Best Narrative Use in Vertical Short Drama |
| :--- | :--- | :--- | :--- |
| **Tight MCU (Hero Anchor)** | `85mm anamorphic` | Chest-up, shallow DoF | Emotional confrontation, micro-expression hooks, episode cold-open |
| **Exterior / Prop Medium Shot** | `50mm anamorphic` | Waist-up / mid-torso | Environmental transitions (rain alley), prop reveals (sealed dossier) |
| **Dramatic Two-Shot** | `40mm anamorphic` | Mid-torso dual framing | Power-struggle confrontations; both actors angled 3/4 toward center line to maximize face legibility in narrow 9:16 width |

---

## 4. Shot-by-Shot Production Breakdown

### Shot 01 — High-Rise Boardroom Confrontation (`shot_01_boardroom.webp`)
- **Role:** Canonical Identity Reference Anchor (`REF_ID_001`)
- **Framing:** Tight MCU · 85mm anamorphic · slightly off-center looking camera-left
- **Lighting:** Cool steel-blue Manhattan twilight through floor-to-ceiling glass; soft cool key on face; crisp rim separating dark bun from dark glass mullions
- **I2V Motion Directive (4.0s clip):**
  - *Camera:* Ultra-slow 3% push-in on 85mm axis (locked tripod micro-drift).
  - *Subject:* Controlled breath inhale, subtle tightening of jaw, sharp 2-degree eye focus shift off-camera left; zero exaggerated head bobbing.
  - *Environment:* Faint city bokeh flicker; subtle glass reflection stability.

### Shot 02 — Manhattan Rain-Soaked Neon Alley (`shot_02_rain_alley.webp`)
- **Role:** Exterior Weather Continuity & Wardrobe Layering Stress Test
- **Reference Input:** `REF_ID_001` (Shot 01)
- **Framing:** Medium Shot · 50mm anamorphic · guarded gaze camera-right
- **Lighting:** Neo-noir streetlamp backlight catching falling rain streaks; wet specular highlights on trench shoulders; amber/crimson/cyan reflections on wet asphalt
- **I2V Motion Directive (4.5s clip):**
  - *Camera:* Subtle handheld breathing sway (low-amplitude cinema stabilizer feel).
  - *Subject:* Micro eye-scan from center to camera-right, slight shoulder tension, stray rain-dampened hair wisps fluttering gently in night breeze.
  - *Environment:* Continuous diagonal rain streaks, drifting Manhattan street steam in mid-ground, slow yellow cab taillight bokeh pass.

### Shot 03 — Luxury Penthouse Confidential Reveal (`shot_03_penthouse_reveal.webp`)
- **Role:** Rear 3/4 Over-the-Shoulder Cliffhanger & Hand/Prop Anatomy Verification
- **Reference Input:** `REF_ID_001` (Shot 01)
- **Framing:** Over-the-Shoulder MS · 50mm anamorphic · rear 3/4 torso turning sharply back toward lens
- **Lighting:** Warm golden tungsten architectural lamps contrasting against dark marble, walnut paneling, and cool night skyline outside glass
- **I2V Motion Directive (4.0s clip):**
  - *Camera:* Slow subtle arc-left parallax (5 degrees) tightening slightly on her eyes.
  - *Subject:* Starts looking slightly away, completes a deliberate icy over-the-shoulder glance directly into the lens; fingers maintain rock-solid grip on the crimson sealed folder (no morphing clasp).
  - *Environment:* Stable warm lamp glow; zero flickering wall textures.

### Shot 04 — Luxury Hotel Corridor Two-Shot (`shot_04_two_shot_confrontation.webp`)
- **Role:** Multi-Character Vertical Blocking & Eye-Line Continuity Proof
- **Reference Input:** `REF_ID_001` (Shot 01)
- **Framing:** Medium Two-Shot · 40mm anamorphic · Rival left (3/4 profile), Elena right (3/4 profile)
- **Lighting:** Warm brass corridor sconces receding along walnut walls; controlled directional shadow separating foreground silhouettes
- **I2V Motion Directive (5.0s clip):**
  - *Camera:* Slow linear dolly-in down the corridor centerline toward the tension gap between both faces.
  - *Subject A (Rival):* Slight forward lean, tense jaw micro-movement delivering quiet threat line.
  - *Subject B (Elena):* Unblinking locked eye-line, micro chin lift of defiance, steady breathing.

---

## 5. Batch QA Acceptance Rubric (Production Gate)

Every batch delivery undergoes a 5-gate pass/fail audit before moving into I2V generation. Any score below threshold triggers a targeted single-shot regeneration using locked seed + tightened delta prompt:

| Gate | Metric | Pass Threshold | Verification Method |
| :--- | :--- | :--- | :--- |
| **G1 · Identity Lock** | Facial geometry, eye color, nose/brow/lip fidelity vs. Anchor | **≥ 9.0 / 10** | Side-by-side 1:1 crop comparison against `REF_ID_001` |
| **G2 · Micro-Prop Lock** | Lapel pin shape/placement, pearl earrings, hair bun parting | **100% Present** | Visual checklist on 200% zoom inspection |
| **G3 · Anatomy Integrity** | Finger count, hand-prop contact physics, neck/shoulder alignment | **Zero Defects** | Manual inspection of every visible hand & edge silhouette |
| **G4 · Text & Artifact Hygiene** | Zero garbled text, zero watermarks, zero floating bokeh glitches | **Zero Tolerance** | Full-frame scan on dark & bright background zones |
| **G5 · 9:16 Safe-Zone & Color** | Exact 9:16 aspect ratio; eyes above bottom-third subtitle zone | **100% Compliant** | Overlay check for 18% bottom caption zone & 12% right UI rail |

---

## 6. I2V First/Last Frame Handoff SOP

1. **Keyframe Lock First:** Never iterate on character identity inside a video model. Lock 100% of facial, wardrobe, and lighting continuity in still keyframes first (lower cost, 10× faster director sign-off).
2. **Start-Frame vs. Start+End Frame Routing:**
   - Use **Start-Frame Only** for subtle dialogue/reaction beats (Shots 01, 02, 04) to keep motion organic and prevent unnatural morphing interpolation.
   - Use **Start + End Frame** when a beat requires a deterministic spatial transition (e.g., turning 90° from facing window to direct-to-lens cliffhanger in Shot 03).
3. **Motion Budget Cap:** Keep camera motion under `15%` displacement per 4-second clip in vertical 9:16; excessive panning causes motion blur that breaks facial identity encoders.
4. **Delivery Packaging:** Each scene folder exports:
   - `keyframes/` (master 1080×1920 PNG + web preview WebP)
   - `prompts.json` (anchor prompt, delta prompt, negative prompt, seed/engine metadata)
   - `i2v_sheet.md` (clip duration, camera move, emotion beat, dialogue timecode cue)
