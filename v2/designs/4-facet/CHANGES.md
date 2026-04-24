# Design 4 "The Facet" - v1 to v2 Changes

## Crystal structure
- Reframed crystal metaphor from decorative gem to precision-engineered structure with sharper, more angular cuts
- Introduced deliberate left-dark/right-light color split on logo and icon (teal left, amber right) to suggest intentional light refraction instead of random color distribution
- Reduced color palette to 3 opacity levels per side (max 4 total), eliminating near-duplicate opacity values

## Polygon reduction
- **icon.svg**: Reduced from 17 polygons + 8 lines + 1 outline (26 elements) to 9 polygons + 2 structural lines + 1 outline (12 elements)
- **logo.svg**: Reduced from 7 polygons + 7 lines + 1 outline to 5 polygons + 1 structural line + 1 outline
- All avatars simplified to fewer, higher-contrast facets

## Opacity contrast
- Established minimum 0.15 delta between adjacent facets (v1 had pairs at 0.10 vs 0.12 which were functionally identical)
- Increased overall contrast range: lightest facet now at 0.15, darkest at 0.60 (previously 0.10 to 0.35 in many avatars)

## Shared visual DNA across avatars
- Added consistent central facet point marker (small diamond shape at origin) to every avatar, providing shared structural identity
- All avatars now use a consistent structural center line or cross element
- Maintained distinct outer silhouettes (triangle, hexagon, diamond, column, etc.) while unifying interior treatment

## Sub-pixel edge lines fixed
- Removed all stroke-width 0.5 / opacity 0.3 edge lines that vanished below 64px
- Structural lines now use stroke-width 1.5+ and opacity 0.6+ for visibility at small sizes
- Outer strokes standardized to stroke-width 2 (avatars) and 1.8 (logo/icon)

## Crystal sizing
- Reduced crystal fill from 70-80% to 50-60% of circle diameter in all avatars, adding breathing room
- Icon crystal scaled down proportionally within the 100x100 viewBox

## Logo text
- Replaced system font text element with path-based letterforms for rendering robustness across environments

## Avatar-specific improvements
- **avatar-technology-research.svg**: Reduced from 14 polygons + 5 lines to 8 facets + structural cross (cleaner faceted sphere)
- **avatar-ux-research.svg**: Reduced head facets from 6 to 4, removed invisible zero-opacity stroke hack
- **avatar-prioritization.svg**: Increased opacity deltas between layers (top=0.55, mid=0.40, bottom=0.25) for clear visual hierarchy
- **avatar-production-feedback.svg**: Reduced from 9 facets to 4 quadrant facets, pulse line stroke increased to 2.5
- **avatar-code.svg**: Removed redundant inner edge lines (6 lines eliminated), kept structural center line only
