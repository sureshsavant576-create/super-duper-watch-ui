# Phase 4 — Figma Project Foundation & Quality Control Guide

**Selected Concept**: **Concept 2 — *Kinetic Monolith*** (Gen-Z / Fastrack Smart editorial digital direction)
**Canvas Specification**: `390 × 450 px` Rectangular (`WF Design kit final.pdf`, p. 5)

> **Important Environment Note**: Because this workspace does not have direct API write access to your Figma account, I have generated importable SVG workspace scaffolds in `figma-scaffolds/` rather than claiming a live Figma file was created.

---

## 1. Figma File Architecture (Respecting Both Handbook & Mentor Rules)

In the AMA and Introductory sessions, the mentor specifically instructs **not** to include explanatory pitch pages, research notes, or concept statements inside the **submitted** Figma link (`introductionary session.txt`, 38:46–38:52; `ASK ME ANYTHING VIDEO.txt`, 25:06–25:54).

Use this split so your workflow stays organized **and** 100% submission-compliant:

### Private Working Draft Pages (Keep locally or strip before sharing final link)
- `00 — Reference and Requirements` *(optional private reference screenshots/palette swatches)*
- `01 — Selected Concept` *(optional private moodboard/sketches — remove before submitting link)*

### Submission-Ready Figma File Pages
- `02 — Active Watch Face`
  - Frame: `Kinetic_Monolith_Active_390x450` (`390 × 450 px`)
- `03 — Ambient / Always-On Display` *(optional)*
  - Frame: `Kinetic_Monolith_AOD_390x450` (`390 × 450 px`)
- `04 — Components and Assets`
  - Reusable clean vector icons (`>= 25 × 25 px`), progress bar primitives, and decorative ticks
- `05 — Final Exports`
  - Duplicate flattened-guide export frames (with `GUIDES_HIDE_BEFORE_EXPORT` hidden) ready for `2x` (`780 × 900 px`) and `3x` (`1170 × 1350 px`) PNG export

---

## 2. Step-by-Step Figma Workspace Setup

1. **Create a new Figma Design file** named `Titan_WFDC2026_Kinetic_Monolith`.
2. **Import the scaffolds**:
   - Drag [kinetic-monolith-390x450-workspace.svg](../figma-scaffolds/kinetic-monolith-390x450-workspace.svg) onto page `02 — Active Watch Face`.
   - Drag [kinetic-monolith-390x450-aod-workspace.svg](../figma-scaffolds/kinetic-monolith-390x450-aod-workspace.svg) onto page `03 — Ambient / Always-On Display`.
3. **Convert the imported SVG wrapper into a proper Figma Frame**:
   - Select the imported frame, verify its size is exactly `W: 390`, `H: 450`, and set **Clip content** ON (if previewing corner rounding, note that `WF Design kit final.pdf` p. 5 shows rounded corners visually without a mandated px radius — export your final PNG on the full `390 × 450 px` frame or plain background per `ASK ME ANYTHING VIDEO.txt` 28:13–28:40).
   - **Lock** the `GUIDES_HIDE_BEFORE_EXPORT` group (`Ctrl + Shift + L` / `Cmd + Shift + L`) while designing, and **hide/delete** it before final PNG export.
4. **Create Figma Color Variables / Styles (60-30-10 Rule)**:
   - `Primary / Carbon Pitch (60%)`: `#09090B`
   - `Primary / Graphite Surface`: `#18181B`
   - `Secondary / Chalk White (30%)`: `#F4F4F5`
   - `Secondary / Zinc Divider`: `#27272A`
   - `Secondary / Muted Silver`: `#A1A1AA`
   - `Accent / Signal Coral (10%)`: `#FF4D2D`
5. **Verify Fonts in Figma (Commercially Free — Google Fonts)**:
   - Primary Time Display: **`Barlow Condensed`** (ExtraBold / Bold — SIL Open Font License, built into Figma Google Fonts)
   - Telemetry & Date/Day: **`JetBrains Mono`** (Medium / SemiBold — SIL Open Font License, built into Figma Google Fonts)
   - *Do not use fonts smaller than `21 px` anywhere.*
6. **Maintain Clean Layer Naming** (per `Participant Instructions.pdf`, p. 2–3 & `introductionary session.txt`, 46:53–47:37):
   - Every complication's icon, label/value, and progress bar must stay grouped together inside its named group (`Complication_Battery`, `Complication_Date_Day`, `Complication_Heart_Rate`, `Complication_Steps`) with zero generic names like `Frame 142` or `Rectangle 8`.

---

## 3. Quality Control Checklist (Before Exporting & Submitting)

Check every item below before moving to Phase 7 submission:

- [ ] **1–2 Second Readability**: Does the stacked time (`HH` / `MM`) register immediately before any other element?
- [ ] **Visual Hierarchy**: Is primary time noticeably larger than all complications, and is the `10%` Signal Coral accent guiding focus rather than competing everywhere?
- [ ] **Inner Safe Area (Zone A)**: Are all time digits, icons, date, and metric numbers strictly inside the `318 × 378 px` Zone A boundary?
- [ ] **Outer Area (Zone B)**: Are only decorative edge ticks, lines, or background texture placed in the outer `36 px` Zone B margin?
- [ ] **Font Licensing**: Are all fonts commercially free (`Barlow Condensed`, `JetBrains Mono` from Google Fonts) with zero Adobe Fonts or self-drawn custom typefaces?
- [ ] **Minimum Font Size (`>= 21 px`)**: Check *every single text layer* in Figma — nothing may be `20 px` or smaller.
- [ ] **Minimum Icon Size (`>= 25 px`)**: Check *every icon frame/vector* (`Battery`, `Heart Rate`, `Steps`) — bounding box must be at least `25 × 25 px`.
- [ ] **Contrast & 60-30-10 Balance**: Does white/coral text have crisp contrast against `#09090B`, and does `#09090B` cover ~60% of visual weight, neutrals ~30%, and `#FF4D2D` ~10%?
- [ ] **Clutter-Free Restraint**: Only purposeful metrics (Time, Day/Date, Steps, Heart Rate, Battery); no decorative filler widgets.
- [ ] **Restrictions Check**: No Titan/Fastrack/third-party logos, no slogans/descriptive text on the watch face, and zero animations.
- [ ] **Originality Check**: Distinctly your own composition (not copied from templates).
- [ ] **Small-Size & 30° Viewing Angle Test**: Zoom Figma out to `25%–35%` (approx. physical wrist size on monitor) and tilt your screen/head ~30° — are time, HR, steps, and battery still unmistakable?
- [ ] **Figma File Hygiene**: `GUIDES_HIDE_BEFORE_EXPORT` hidden/removed, no unnamed layers (`Frame 142`), no explanatory pitch pages inside the submission link, and **Can Edit** permission enabled.
