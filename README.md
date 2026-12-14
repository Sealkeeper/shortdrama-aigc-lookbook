# Vertical Short-Drama AIGC Lookbook — Character Consistency & Storyboard Pipeline

> **Production-grade 9:16 vertical short-drama keyframe pack & character-lock workflow powered by Nano Banana.**
>
> **Live Interactive Lookbook:** [https://sealkeeper.github.io/shortdrama-aigc-lookbook/](https://sealkeeper.github.io/shortdrama-aigc-lookbook/)

---

## Overview

Modern North American vertical short dramas (*ReelShort*, *DramaBox*, *ShortMax* format) live or die in the first 3 seconds: audiences expect prestige-TV visual polish (**HBO *Succession* / *Billions* aesthetic**) combined with **strict frame-to-frame character identity continuity** across drastically different lighting, weather, camera angles, and two-shot blocking.

This repository showcases an end-to-end **Nano Banana Reference-Anchor Storyboard & I2V Handoff Pipeline** built around a single locked protagonist (**Elena Vance**) across 4 distinct narrative beats:

| Shot | Beat | Framing & Lens | Lighting / Environment | Consistency Proof |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **Boardroom Confrontation** | Tight MCU · 85mm Anamorphic | Cool twilight steel-blue · Manhattan high-rise glass | Master Character Identity Anchor |
| **02** | **Rain-Soaked Neon Alley** | Medium Shot · 50mm Anamorphic | Neo-noir night · Wet neon bokeh + falling rain | Outer coat layering while preserving lapel pin & blouse |
| **03** | **Penthouse Reveal** | Over-the-Shoulder MS · 50mm | Warm golden tungsten · Dark walnut & marble | Rear 3/4 look-back + prop grip anatomy (crimson dossier) |
| **04** | **Corridor Two-Shot** | Dramatic Two-Shot · 40mm | Moody warm sconce / shadow contrast | Multi-character vertical 9:16 blocking & locked eye-line |

---

## Keyframe Showcase (9:16 Vertical)

<table>
  <tr>
    <td align="center" width="25%">
      <img src="docs/assets/shot_01_boardroom.webp" alt="Shot 01 - High-Rise Boardroom Confrontation" width="100%" /><br/>
      <sub><b>Shot 01 · Boardroom Anchor</b><br/>85mm MCU · Cool Twilight</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/assets/shot_02_rain_alley.webp" alt="Shot 02 - Manhattan Rain Alley" width="100%" /><br/>
      <sub><b>Shot 02 · Rain-Soaked Alley</b><br/>50mm MS · Neo-Noir Neon</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/assets/shot_03_penthouse_reveal.webp" alt="Shot 03 - Penthouse Confidential Reveal" width="100%" /><br/>
      <sub><b>Shot 03 · Penthouse Reveal</b><br/>50mm OTS · Warm Amber</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/assets/shot_04_two_shot_confrontation.webp" alt="Shot 04 - Two-Shot Corridor Confrontation" width="100%" /><br/>
      <sub><b>Shot 04 · Hotel Two-Shot</b><br/>40mm 2-Shot · Dual Blocking</sub>
    </td>
  </tr>
</table>

---

## Core Engineering Highlights

- **Single-Anchor Reference Locking (Nano Banana):** Shot 01 establishes the canonical facial geometry, skin micro-texture, center-parted dark-brown low bun, pearl stud earrings, charcoal wool blazer, ivory silk blouse, and a **distinctive brushed-gold hollow triangular lapel pin** acting as a verifiable continuity marker across all downstream generations.
- **Zero-Artifact Visual QA:** Every frame passes a 5-gate inspection checklist (facial similarity, micro-prop fidelity, 5-finger hand anatomy, zero garbled text/watermarks, and 9:16 mobile safe-zone framing).
- **I2V Production Ready:** Each shot in the interactive lookbook ships with exact **First/Last Frame motion directives**, camera push/pan envelopes, ambient physics notes, and negative prompt guardrails ready for Kling / Runway / Seedance / Hailuo I2V pipelines.

---

## Documentation & Deliverables

- **Interactive Web Lookbook:** [`docs/index.html`](docs/index.html) — Dark cinema 9:16 gallery with shot switcher, high-resolution lightbox inspection, one-click expandable prompt cards, I2V motion specs, and consistency QA telemetry.
- **Production Consistency Bible & SOP:** [`docs/CONSISTENCY_BIBLE.md`](docs/CONSISTENCY_BIBLE.md) — Complete English character anchor specification, negative prompt lexicon, vertical lens grammar, batch QA scoring matrix, and I2V transition workflow.

---

## Repository Structure

```text
.
├── README.md
└── docs/
    ├── index.html                   # Interactive 9:16 Short-Drama Lookbook (GitHub Pages root)
    ├── CONSISTENCY_BIBLE.md         # Character Anchor Spec, Negative Lexicon, QA Rubric & I2V SOP
    └── assets/
        ├── shot_01_boardroom.webp
        ├── shot_02_rain_alley.webp
        ├── shot_03_penthouse_reveal.webp
        └── shot_04_two_shot_confrontation.webp
```
