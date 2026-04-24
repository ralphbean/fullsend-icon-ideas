# Design 4 "The Facet" - v2 to v3 Changes

## Logo
- Replaced hand-drawn path letterforms with clean geometric block letters built from rectangles -- eliminates the self-intersecting "s" glyph and wobbly curves
- Removed unused `linearGradient` with id `facet-grad` from defs
- Added central facet point marker (was missing from logo crystal)
- Standardized outer edge stroke to 2.0, structural line to 1.5

## Icon
- Scaled central facet point marker from 6x6 to 8x8 diamond with a 1.5 stroke for visibility at 32px
- Standardized outer edge stroke from 1.8 to 2.0
- All internal structural lines confirmed at 1.5

## All Avatars - Shared Changes
- Added teal or amber accent facet to every avatar, bridging the brand color identity across the set
- Scaled all central facet point markers up to 8-unit diamond shapes with explicit 1.5 stroke for small-size legibility
- Standardized all stroke-widths to exactly two tiers: 2.0 for primary/outer, 1.5 for internal/structural (no exceptions)

## Avatar-Specific Changes

### Triage
- Background already teal; added amber accent facet at prism tip to thread brand colors

### Code
- Added angular bracket (`< >`) elements within the hexagonal crystal to convey code concept
- Added teal accent facet at top of hexagon
- Reduced center line opacity slightly to avoid conflict with bracket elements

### Review
- Added teal accent facet at diamond top
- Standardized lens ellipse stroke to 1.5

### Architecture Drift
- Added teal accent facet at top cap of columnar crystal
- Changed fracture line from stroke-linecap="round" to stroke-linejoin="miter" for angular aesthetic
- Standardized fracture line stroke from 2.5 to 2.0, crack branches confirmed at 1.5

### Prioritization
- Shifted entire three-layer stack up ~4px (translate y from 40 to 36) to center vertically
- Reduced from 9 polygons to 6 polygons (two per layer: top face + front face)
- Added amber accent facet on top layer

### Feature Refinement
- Changed rough-side stroke-linejoin from "round" to "miter" for angular consistency
- Added teal accent facet on the refined side
- Standardized outer rough shape stroke to 2.0, internal cut facets to 1.5

### Technology Research
- Replaced generic circular sphere with faceted lens shape (wide horizontal octagon with pointed sides)
- Restructured all 8 facets to fit lens geometry
- Added teal accent facet at top

### UX Research
- Added amber accent facet at keyhole head
- Standardized all strokes to 2.0 outer, 1.5 internal

### Upstreaming
- Added teal accent facet at arrow tip
- Standardized all strokes to 2.0/1.5 tiers

### Production Feedback
- Changed pulse line from stroke-linecap="round" stroke-linejoin="round" to stroke-linecap="butt" stroke-linejoin="miter" for sharp angular aesthetic
- Standardized pulse stroke from 2.5 to 2.0
- Added amber accent facet at top of octagon
