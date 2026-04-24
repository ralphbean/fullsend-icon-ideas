# Design 1 "The Dispatch" - v2 to v3 Changes

## Canonical Dispatch Mark
- Replaced ambiguous concave-backed diamond chevron with a clean, bold right-pointing triangle
- This single canonical shape is now used recognizably in every asset (icon, logo, all avatars)
- Triangle is large enough to read clearly at 16px rendering

## Icon (icon.svg)
- Replaced concave-notched diamond (`-16,-28 20,0 -16,28 -6,0`) with clean triangle (`34,22 72,50 34,78`)
- Triangle has no concave back, reads unambiguously at all sizes including 16px

## Logo (logo.svg)
- Added pill-shaped navy background container (`rect` with `rx="42"`) for visual cohesion with icon
- Dispatch mark now renders white-on-navy, matching the icon treatment
- Replaced all `<text>` elements with actual `<path>` outlines for every letter in "fullsend"
- No system font dependencies remain; fully portable across all renderers
- "send" accent underline retained beneath the path-based wordmark

## Avatar - Architecture Drift (avatar-architecture-drift.svg)
- Changed background color from `#6D28D9` (purple) to `#475569` (dark blue-gray)
- Now clearly distinguishable from upstreaming (`#8B5CF6`)
- Replaced small compass elements with larger dispatch mark + drift line motif
- All elements meet 12-unit minimum size in 80-unit viewBox

## Avatar - UX Research (avatar-ux-research.svg)
- Reversed arrow direction: now points RIGHT (outward) instead of left (backward)
- Uses canonical dispatch triangle shape instead of ad-hoc left-pointing triangle

## Avatar - Code (avatar-code.svg)
- Replaced sub-pixel arrow tip polygons with canonical dispatch triangle at center
- Increased bracket stroke-width from 3.5 to 4 for better 16px legibility
- All elements now exceed 12x12 unit minimum

## Avatar - Production Feedback (avatar-production-feedback.svg)
- Reduced from 5 elements to 3 distinct visual elements (pulse line, dispatch mark, return arc)
- Simplified pulse polyline from 6 points to 5
- Replaced separate line + polygon arrow with single canonical dispatch triangle
- Increased stroke-width to 3.5 for consistency

## Avatar - Review (avatar-review.svg)
- Replaced checkmark-inside-lens + polygon-handle with canonical dispatch mark inside lens
- Increased magnifying glass circle radius from 12 to 14 for better legibility
- Increased stroke-width to 3.5

## Avatar - Technology Research (avatar-technology-research.svg)
- Replaced angled telescope body (small polygon) with larger lens circle + dispatch mark inside
- Enlarged sparkle elements (rect width 3->4, height 8->12) to meet 12-unit minimum

## Avatar - Triage (avatar-triage.svg)
- Replaced downward-pointing arrow with canonical right-pointing dispatch triangle above funnel
- Increased funnel and output element sizes

## Avatar - Feature Refinement (avatar-feature-refinement.svg)
- Replaced inner diamond with canonical dispatch triangle at center of iteration loop
- Increased loop stroke-width from 3 to 3.5

## Avatar - Prioritization (avatar-prioritization.svg)
- Replaced complex arrow polygon (7 points) with canonical dispatch triangle (3 points)
- Increased bar heights from 6 to 8 units for 16px legibility

## Avatar - Upstreaming (avatar-upstreaming.svg)
- Increased merge branch stroke-width from 3 to 3.5
- Enlarged arrow head for consistency

## Cross-cutting
- All avatars use white-on-color scheme consistently
- Icon and logo use white-on-navy consistently
- Canonical dispatch mark (right-pointing triangle) appears in every single asset
- Minimum element size enforced at 12x12 units in the 80-unit viewBox
- Architecture-drift and upstreaming are now completely different hues (blue-gray vs purple)
