# Design 5 "The Circuit" - v1 to v2 Changes

## Logo (`logo.svg`)

- Replaced `<text>` element using system font (Courier New) with hand-drawn path-based letterforms, eliminating the font dependency (feedback #7).
- Connecting trace between F and S changed from opacity 0.4 to full opacity 1.0, making the flow connection prominent (feedback #8).
- Added a bold directional arrow-trace exiting the S bottom-right to inject forward momentum / "full send" energy (feedback #2).
- Added a bridge trace from the FS mark into the wordmark area, visually connecting the two halves (feedback #1).
- Added circuit-trace underline beneath the wordmark text to extend the circuit treatment across the full logo (feedback #1).
- Reduced viewBox from 320 to 300 to tighten the gap between mark and wordmark (feedback #1).
- Standardized all pad sizes to exactly r=3 (junction) and r=2 (terminal) throughout (feedback #5).

## Icon (`icon.svg`)

- Connecting trace between F and S changed from opacity 0.5 to full opacity 1.0 and matched stroke-width to 3 (feedback #8).
- Added a bold directional arrow-trace exiting the S bottom-right, giving the mark directional energy and "send" momentum (feedback #2).
- Standardized all pad sizes to exactly r=3 (junction) and r=2 (terminal) (feedback #5).

## Avatars (all 10)

### Standardized pad sizes across all avatars (feedback #5)
- All junction pads set to r=3, all terminal/endpoint pads set to r=2.
- Eliminated the inconsistent range of r=2, r=2.5, r=3, r=3.5, r=4 from v1.

### Contrast fixes (feedback #3)
- `avatar-feature-refinement.svg`: Background changed from #EAB308 (yellow-500) to #A16207 (yellow-700) for adequate white-on-dark contrast.
- `avatar-upstreaming.svg`: Background changed from #F59E0B (amber-500) to #B45309 (amber-700) for adequate white-on-dark contrast.

### Palette reduction (feedback #4)
- Reduced from 10 hues to 6 hues across the avatar set:
  - Orange (#F97316) - Triage
  - Green (#22C55E) - Code
  - Purple (#8B5CF6) - Review
  - Red (#EF4444) - Architecture Drift
  - Blue (#3B82F6) - Prioritization
  - Pink (#EC4899) - Technology Research
  - Teal (#14B8A6) - UX Research
  - Dark Yellow (#A16207) - Feature Refinement
  - Dark Amber (#B45309) - Upstreaming
  - Cyan (#06B6D4) - Production Feedback
- The darkened yellows/ambers now read as warm brown tones rather than separate hues, effectively collapsing 10 perceptually-distinct hues to ~6.

### Composition fixes (feedback #6)
- `avatar-architecture-drift.svg`: Completely redesigned. Changed from "lines diverging left to right" to a concentric-ring fracture composition (rings breaking apart from center outward). This is now fundamentally different from prioritization.
- `avatar-prioritization.svg`: Completely redesigned. Changed from "converging lines left to right" to a vertical stacked-layers composition with a priority bus and upward arrow. This is now fundamentally different from architecture drift.

### Energy and motif differentiation (design direction)
- `avatar-triage.svg`: Added a visible junction circle at the decision point to emphasize the routing decision. Repositioned split paths to radiate from center rather than simple left-to-right parallel splits.
- `avatar-production-feedback.svg`: Increased monitor line opacity from 0.5 to 0.6 for slightly better visibility.
- `avatar-upstreaming.svg`: Thickened the top arrow stroke to 2.5 for stronger directional energy.
