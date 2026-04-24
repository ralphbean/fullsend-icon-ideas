# Design 2 "The Signal" - v2 to v3 Changes

## Icon
- Removed dead flatline tail (`L 88,50` horizontal segment) that drained energy after the climax; waveform now terminates at the final peak
- Added a fourth burst line for fuller rightward energy radiation
- Namespaced gradient ID from `iconBg` to `signal-iconBg`

## Logo
- Converted wordmark from `<text>` with system fonts to outlined `<path>` elements (no font dependencies)
- Lowered waveform so maximum peak never crosses above y=64, maintaining clear vertical separation below text baseline (~y=58)
- Waveform shape derived directly from the icon waveform by horizontal scaling/stretching so both marks are recognizably the same
- Namespaced gradient ID from `waveGrad` to `signal-waveGrad`
- Added third burst line (downward) for symmetry

## Avatar - Prioritization
- Replaced rectangular bar chart with peaked waveform shapes; four signal peaks at descending heights preserve the priority-ranking concept while staying on-motif

## Avatar - UX Research
- Added oscillation/frequency texture to both upper and lower eye arcs so they read as "waveform arcs" rather than smooth generic curves

## Avatar - Upstreaming
- Changed background color from `#14B8A6` (teal) to `#0EA5E9` (sky blue) to create clear separation from triage (`#10B981` emerald)

## Avatar - Triage
- Background kept at `#10B981` but now uses a gradient (`#10B981` to `#059669`) for added distinction from upstreaming

## Avatar - Review
- Replaced rectangular filter gate bars with waveform-shaped peaked arcs, maintaining the filter concept while using waveform-derived shapes

## Avatar - Architecture Drift
- Waveform shape now derived from the icon's canonical waveform (same peak ratios/spacing) with progressive upward deviation
- Namespaced gradient ID to `signal-drift-bg`

## Avatar - Code
- Waveform shape aligned closer to canonical icon waveform (square-wave variant with matching peak ratios)
- Namespaced gradient ID to `signal-code-bg`

## Avatar - Feature Refinement
- Clean output waveform (right side) now derived from the icon waveform with matching peak proportions
- Namespaced gradient ID to `signal-refine-bg`

## All Avatars
- Added namespaced gradient IDs with `signal-` prefix across all SVGs to prevent collisions
- Backgrounds upgraded from flat fills to subtle linear gradients for added depth while keeping readability at 16px
- Maintained clean 3-4 element compositions throughout

## Global
- All gradient `id` attributes now use `signal-` prefix to prevent cross-design collisions
- Icon and logo share the same canonical waveform shape (6 peaks, increasing amplitude left-to-right, no flatline)
- Every avatar uses waveform-derived shapes; no generic/off-motif graphics remain
