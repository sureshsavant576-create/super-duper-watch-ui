# Phase 5 & 6 — Figma Production Blueprint (*Kinetic Monolith*)

Use this specification sheet to assemble your final watch face in Figma using the modular SVG assets in `assets/kinetic-monolith/` and scaffolds in `figma-scaffolds/`.

> **Compliance Guardrail**: All individual background and icon assets are provided as modular components; **you** assemble the composition and set the live Figma typography for the time display and complications so the final design is genuinely your own creation.

---

## 1. Exact Canvas & Safe Area Bounds
- **Root Frame**: `Kinetic_Monolith_Active_390x450` — `W: 390 px`, `H: 450 px`
- **Zone A (Inner Safe Area)**: `X: 36`, `Y: 36`, `W: 318`, `H: 378`
- **Zone B (Outer Decorative Perimeter)**: `0–36 px` margin on all four edges (decorative ticks & brackets only)

---

## 2. Exact Layer Stack & Coordinate Spec

### Layer 1 — `BG_Base_Layer`
- Drop in `assets/kinetic-monolith/bg-carbon-mesh-390x450.svg` at `X: 0, Y: 0, W: 390, H: 450`.

### Layer 2 — `Decor_Zone_B_Layer`
- Drop in `assets/kinetic-monolith/decor-zone-b-telemetry-390x450.svg` at `X: 0, Y: 0, W: 390, H: 450`.
- *Verify*: No text, icons, or numbers touch `X < 36`, `X > 354`, `Y < 36`, or `Y > 414`.

### Layer 3 — `Complication_Battery` *(Top-Left inside Zone A)*
- **Icon**: `assets/kinetic-monolith/icon-battery-28x28.svg` at `X: 36, Y: 43, W: 28, H: 28` *(>= 25 px)*
- **Value Text**: `"92%"` at `X: 72, Y: 44`
  - Font: `JetBrains Mono` | Weight: `SemiBold` | Size: **`22 px`** *(>= 21 px)* | Color: `#F4F4F5`

### Layer 4 — `Complication_Date_Day` *(Top-Right inside Zone A)*
- **Text**: `"THU 27"` at `X: 254, Y: 44` (Right-aligned to `X = 354`)
  - Font: `JetBrains Mono` | Weight: `SemiBold` | Size: **`22 px`** *(>= 21 px)* | Letter-spacing: `4%` | Color: `#A1A1AA` (with `27` optionally highlighted in `#F4F4F5`)

### Divider Hairline (Structural Rhythm inside Zone A)
- Horizontal `1 px` line: `X: 36, Y: 88, W: 318, H: 1`, Fill `#27272A`
- Vertical `1 px` line: `X: 232, Y: 98, W: 1, H: 236`, Fill `#27272A`
- Horizontal `1 px` line: `X: 36, Y: 344, W: 318, H: 1`, Fill `#27272A`

### Layer 5 — `Time_Display_Primary` *(Hero Left Column inside Zone A)*
- **Hours Text**: `"10"` at `X: 36, Y: 94` (Width ~`184 px`, Align Left)
  - Font: `Barlow Condensed` | Weight: `ExtraBold` | Size: **`132 px`** | Line-height: `112 px` (`85%`) | Letter-spacing: `-2%` | Color: `#F4F4F5`
- **Minutes Text**: `"42"` at `X: 36, Y: 214` (Width ~`184 px`, Align Left)
  - Font: `Barlow Condensed` | Weight: `ExtraBold` | Size: **`132 px`** | Line-height: `112 px` (`85%`) | Letter-spacing: `-2%` | Color: `#FF4D2D` *(10% accent focal anchor)*

### Layer 6 — `Complication_Heart_Rate` *(Middle-Right Column inside Zone A)*
- **Icon**: `assets/kinetic-monolith/icon-heart-28x28.svg` at `X: 250, Y: 146, W: 28, H: 28` *(>= 25 px)*
- **Value Text**: `"78"` at `X: 250, Y: 184`
  - Font: `Barlow Condensed` | Weight: `Bold` | Size: **`54 px`** | Line-height: `52 px` | Color: `#F4F4F5`
- **Unit Text**: `"BPM"` at `X: 250, Y: 242`
  - Font: `JetBrains Mono` | Weight: `Medium` | Size: **`21 px`** *(exact minimum — or bump to `22 px` for extra safety)* | Color: `#A1A1AA`

### Layer 7 — `Complication_Steps` *(Bottom Full-Span inside Zone A)*
- **Icon**: `assets/kinetic-monolith/icon-steps-28x28.svg` at `X: 36, Y: 356, W: 28, H: 28` *(>= 25 px)*
- **Value Text**: `"8,450"` at `X: 74, Y: 356`
  - Font: `JetBrains Mono` | Weight: `Bold` | Size: **`24 px`** *(>= 21 px)* | Color: `#F4F4F5`
- **Target Label** *(optional)*: `"/ 10K"` at `X: 274, Y: 358` (Right-aligned to `X = 354`)
  - Font: `JetBrains Mono` | Weight: `Medium` | Size: **`21 px`** *(>= 21 px)* | Color: `#A1A1AA`
- **Progress Bar**: `assets/kinetic-monolith/widget-steps-bar-318x18.svg` at `X: 36, Y: 394, W: 318, H: 18`

---

## 3. Always-On / Ambient Display Spec (`Kinetic_Monolith_AOD_390x450`)
- Background: Solid `#000000` (true OLED off-pixels for battery savings).
- Keep **only**:
  - `10` at `X: 36, Y: 94` (`Barlow Condensed`, `132 px`, `#F4F4F5` fill at `75%` opacity OR `2 px` `#F4F4F5` stroke with no fill)
  - `42` at `X: 36, Y: 214` (`Barlow Condensed`, `132 px`, `#FF4D2D` fill at `80%` opacity OR `2 px` `#FF4D2D` stroke)
  - `THU 27` at `X: 254, Y: 44` (`JetBrains Mono`, `22 px`, `#A1A1AA`)
- Hide Zone B ticks, background grid, and high-density telemetry in AOD.

---

## 4. Phase 6 Automated Pre-Flight Verification Rules
Before exporting from Figma:
1. Hide or delete `GUIDES_HIDE_BEFORE_EXPORT`.
2. Confirm **0 text layers < 21 px** (smallest text in this blueprint is `21 px` on `"BPM"` / `"/ 10K"` — bumping both to `22 px` gives a 1 px safety margin!).
3. Confirm **0 icon bounds < 25 px** (all icons in `assets/kinetic-monolith/` are `28 × 28 px`).
4. Zoom Figma to **30%** and tilt view ~**30°** to confirm `10:42` reads in under 1 second.
5. Export **plain-background PNGs** (no watch frame mockup in the PNG slot!) at **2x (`780 × 900 px`)** and **3x (`1170 × 1350 px`)**.
