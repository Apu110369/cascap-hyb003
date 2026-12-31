---
name: cascap-hyb003
description: Hybrid USA Finance YouTube motion-graphics skill combining Cascap 002 (bold-color hand-cut paper-collage posters, torn-paper banners, tape, red seals, varied camera moves) with Editorial Finance Motion (Cream & Ink precision drafting, real editorial photo cards, highlighter sweeps, deep navy contrast finales) PLUS studio-grade animated graphical presentations & comparisons powered by D3.js / Chart.js / ECharts embedded directly on torn-paper editorial cards. Zero paid API keys ($0 cost). Supports 16:9 Long-form and 9:16 Shorts/Reels/TikTok.
---

# Cascap hyb003 — Hybrid Paper-Collage + Editorial Data Studio (`cascap-hyb003`)

The flagship **all-in-one USA Finance YouTube Director skill** combining three worlds into one cohesive, **$0 API-cost** workflow:

1. **Cascap 002 (Story & Emotion):** Bold-color hand-cut **paper-collage posters** (Cobalt Blue, Mustard Yellow, Vermilion Red, Forest Teal) with torn edges, halftone dots, masking tape, and red wax seals.
2. **Editorial Finance Motion (Authority & Trust):** Warm **Editorial Cream & Ink (`#F5F1E8` / `#0E2233`)** precision blueprints, real golden-hour **taped archival photography**, yellow highlighter sweeps, and hand-drawn red marker circles/arrows.
3. **Graphical Presentation & Comparison Engine (Data Proof):** Crisp, animated financial charts, side-by-side comparisons, money-flow breakdowns, and timelines rendered with **`D3.js` / `Chart.js` / `ECharts`** mounted directly inside **torn-paper editorial cards** — inspired by **The New York Times**, **Vox**, **The Economist**, and **PolyMatter**.

---

## Automatic Beat-by-Beat Mode Routing

Read the voiceover + SRT script beat-by-beat and automatically assign the best visual mode to keep viewer retention high:

| Spoken Beat Type | Auto-Selected Mode | Visual Signature |
| :--- | :--- | :--- |
| **Hook / Big Claim / Emotional Story** | `COLLAGE` (`Cascap 002`) | Bold flat color paper-collage poster (text-free image) + torn-paper banner + odometer + wax seal |
| **Numbers, Trends, Rates, Inflation** | `DATA CHART` (`D3.js` / `Chart.js` / `ECharts`) | Cream drafting canvas or taped ledger card with live animated line/bar/area/waterfall chart + red marker callout |
| **Side-by-Side Comparison (Rent vs Buy, A vs B)** | `COMPARISON` (Split Editorial Cards) | Dual torn-paper or ivory cards with animated horizontal bars, delta badges (`+$1,420/mo`), emerald vs vermilion |
| **Lifestyle / Memory / Real-Life Moments** | `PHOTO COLLAGE` (`Editorial`) | Cohesive warm golden-hour editorial B-roll photos inside tilted taped cards with subtle Ken Burns zoom |
| **Blueprint / System / How It Works** | `BLUEPRINT` (`Editorial SVG`) | Self-drawing architectural/diagram line-art (`stroke-dashoffset`) + step pills + curved red arrow |
| **Big Conclusion / Takeaway / Outro** | `FINALE` (`Deep Ink Navy #0E2233`) | Inverted deep navy canvas with brass glow, timeline nodes, and centered `[HIGHLIGHTED]` verdict question |

---

## Recommended Open-Source Chart & Comparison Repos ($0 Free)

Use the lightest library that matches the visual complexity (all run 100% locally inside HyperFrames + GSAP — **no API keys needed**):

1. **`D3.js`** (`https://github.com/d3/d3`) — **Primary Recommended (Vox / NYT Standard)**
   - Best for: Custom animated SVG line charts, shaded gap comparisons, annotated historical timelines, slope charts, and hand-drawn editorial callouts.
   - Install locally in studio: `npm install d3` (with user permission).
2. **`Chart.js`** (`https://github.com/chartjs/Chart.js`) — **Fastest for Clean Comparisons**
   - Best for: Side-by-side bar charts, stacked mortgage breakdowns (`Principal / Interest / Tax / Insurance`), doughnut/pie allocations, animated tooltips.
   - Install locally in studio: `npm install chart.js`.
3. **`Apache ECharts`** (`https://github.com/apache/echarts`) — **Best for Heavy Finance Dashboards**
   - Best for: Waterfall cash-flow charts, Sankey income-to-expense diagrams, dual-axis stock/rate charts, gauges.
   - Install locally in studio: `npm install echarts`.

> **Crucial Hybrid Rule:** Never drop a raw default Chart.js/ECharts look onto the screen! Always style charts in the **Cascap Palette** (`#0E2233` ink, `#0F8A5F` emerald, `#D64032` vermilion, `#E6A817`/`#FFD43B` brass gold, `#52606D` slate), crisp bold `tabular-nums` labels, minimal gridlines, and mount them inside **torn cream paper or taped archival ivory cards** so data feels **part of the collage**.

---

## Unified Color Palette

- **Paper Collage Beat Colors:** Cobalt Blue `#1B4965` · Mustard Yellow `#E5A91A` · Vermilion Red `#C83E2B` · Forest Teal `#134E4A`
- **Editorial Drafting & Chart Colors:** Editorial Cream `#F5F1E8` · Card Ivory `#FFFDF8` / `#F6EFE0` · Deep Ink Navy `#0E2233` · Slate `#52606D`
- **Data Semantic Accents:** Positive / Affordable / Growth `#0F8A5F` · Negative / Cost / Risk `#D64032` · Highlight / Tape / Emphasis `#FFD43B` / `#E6A817`

---

## Motion & Transition Standards
- **Never repeat adjacent camera moves:** Alternate `slow push-in` → `lateral parallax pan` → `slow rise` → `static payoff hold`.
- **Chart Animation Sync:** Bars grow and line paths draw (`stroke-dashoffset` / tween) strictly during the sentence describing that metric. Key inflection points pop a **red marker circle** or **red wax seal**.
- **Typography Rules:** Text-free AI posters only; ALL titles, labels, chart axes, numbers, and subtitles are crisp, spelling-verified HTML/SVG/GSAP layers.

---

## Subtitles & Safe Zones
- **16:9 Long-Form (`1920×1080`, 30 fps):** Raised bold caption pill at **`bottom: 84px–92px`**.
- **9:16 Shorts / Reels / TikTok (`1080×1920`, 30 fps):** Raised bold caption pill at **`bottom: 185px`**.
- Keep **3–5 words per cue**, crisp `#F8F6F1` text with `#FFD43B` keyword highlights on dark translucent pill (`rgba(14, 34, 51, 0.94)`).

---

## Technical Pipeline & Mandatory QA Checklist
1. **Dependency Check:** Confirm `node`, `npx hyperframes`, `gsap.min.js`, `ffmpeg`/`ffprobe`, and whichever chart library (`d3` / `chart.js` / `echarts`) the video uses. Inform the user before installing missing repos from authentic sources.
2. **Demo-First Rule:** Always deliver a **15–20s demo** before rendering a full long-form video.
3. **Low-RAM Safety:** Always pass `--workers 1` to `npx hyperframes render`.
4. **Audio Mix:** Normalize final VO + subtle ducked bed + soft UI/whoosh SFX to `-15 LUFS` stereo `48 kHz`. Encode H.264 `yuv420p` (`-crf 20 -preset fast -c:a aac -b:a 192k`).
5. **Mandatory Spelling, Grammar & Copy Audit:** Proofread every headline, chart axis, legend, pull quote, and subtitle word-by-word before rendering. Zero typos, everyday clear USA English.
6. **Mandatory Visual QA:** Extract a contact sheet PNG covering EVERY beat/mode transition and inspect with `read_file` for **zero overlaps, legible axes, clean tape/seal alignment, and balanced contrast**.
