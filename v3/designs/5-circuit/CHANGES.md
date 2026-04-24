## v2 to v3 Changes - Design 5 "The Circuit"

### BLOCKING BUG FIX
- **Wordmark letterforms**: Changed from `fill="#F97316" stroke="none"` (invisible on open paths) to `fill="none" stroke="#F97316" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"` so all letterforms render correctly as stroked paths.

### Arrow Direction
- **Arrow exits top-right of S** instead of bottom-right. In both icon.svg and logo.svg, the directional arrow now launches upward and to the right from the top-right corner of the S letterform, conveying upward/outward sending energy instead of "going down."

### Decluttered Right Side of Logo
- **Removed decorative 0.4-opacity trace** (the small decorative trace extending right from the wordmark area).
- **Underline trace set to full opacity** (was 0.6). One strong element instead of two faint ones.

### Avatar Background Colors
- **feature-refinement** (yellow): Changed from `#A16207` (yellow-700) to `#CA8A04` (yellow-600) -- vibrant, not muddy.
- **upstreaming** (amber): Changed from `#B45309` (amber-700) to `#D97706` (amber-600) -- vibrant, not muddy.

### Code Avatar Visual Distinction
- **avatar-code.svg**: Added internal gate detail -- four dot nodes with cross-wires inside the gate rectangle. This visually distinguishes the code avatar from triage and production-feedback, which also use left-to-right centerline flow.

### Stroke Hierarchy Formalized
- Replaced all inline `stroke-width` overrides across all 12 SVGs with three CSS class tiers:
  - `.primary` -- stroke-width: 3
  - `.secondary` -- stroke-width: 2.5
  - `.decorative` -- stroke-width: 2
- Applied consistently via classes instead of ad-hoc inline attributes.

### Architecture Drift Fragments
- **Drift fragment lines** thickened from stroke-width 2 to 2.5 (now use `.secondary` class) and lengthened (e.g., `M 58,16 L 64,12` became `M 58,16 L 66,10`).

### Minimum Size Compliance
- **All pads increased** to minimum r=3 (was r=2 for terminals). Junction pads increased to r=3.5 (was r=3). No element is now below the 16px survival threshold.
- **Tick marks** on production-feedback monitor line lengthened from 4px span to 6px span.
