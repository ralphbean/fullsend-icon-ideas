# Design 6 "Birds Taking Flight" - v1 to v2 Changes

## Logo
- Widened viewBox from 320 to 380 to give birds more room
- Increased all bird sizes by 50%+ (smallest bird wingspan went from ~10px to ~16px)
- Added two-tone coloring: body in #0EA5E9, inner wing overlay in darker #0284C7
- Converted system font text to SVG paths (no more font-family dependency)
- Repositioned birds rightward to use the expanded space

## Icon
- Changed background from dark rounded rectangle (rx=18) to circle (r=48) to unify with avatar design language
- Added second tone (#0284C7) for wings to separate them from body (#0EA5E9)
- Added subtle highlight strokes (#38BDF8) on wings for internal definition
- Added head outline stroke for separation from body
- Changed beak color to lighter #38BDF8 for contrast against the two-tone body

## All Avatars (global changes)
- Replaced flat white fills with tonal variation: off-white tints per-brand-color for body, pure white for wings, lighter tints for tail feathers
- Added subtle wing structure lines (low-opacity strokes in the background color) so wings read as separate from body
- Added distinctive per-bird secondary markers (crests, tail shapes, wing styles) so each agent is identifiable even in grayscale
- Every bird is now in a dynamic, in-motion pose - no resting, perching, or passive postures

## Avatar-specific changes

### Triage (hawk)
- Changed from static upright perch to a dynamic diving scan pose (rotated -20 degrees)
- Added sharp pointed crest as distinctive silhouette marker
- Added fanned tail with tonal variation (#E0F2FE)
- Body uses #F0F9FF tint instead of flat white

### Code (falcon)
- Enlarged tail feathers, split into two distinct angular pieces with #FFE4E6 tint
- Added speed chevrons on body for motion feel
- Added wing spar detail lines
- Body uses #FFF1F2 tint

### Review (eagle)
- Replaced static perched pose with dynamic banking turn (one wing high, one low)
- Removed perch line and feet entirely
- Added distinctive double wing-bar stripe markers
- Added broad flat crest unique to this bird
- Body uses #F7FEE7 tint, tail uses #ECFCCB

### Architecture Drift
- Removed low-opacity (0.4) background flock birds that were invisible at small sizes
- Replaced with a single bold directional arrow showing divergence
- Changed bird to dynamic breaking-from-formation pose with hard bank
- Added distinctive jagged/spiky crest as silhouette marker
- Added distinctive forked tail with tonal split
- Body uses #FAF5FF tint

### Prioritization
- Removed low-opacity (0.35) V-formation trailing birds that were invisible at small sizes
- Replaced with two bolder (opacity 0.6) simplified trailing chevrons
- Added distinctive crown/crest marker (triple-point) for "leader" identity
- Added wing feather detail lines
- Tail uses #FEF3C7 tint, body uses #FFFBEB

### Feature Refinement
- Replaced passive preening pose with dynamic banking turn (controlled agility)
- Removed all preening/grooming elements (turned-back head, feather details)
- Added distinctive long curved tail streamers as silhouette marker
- Added swept-back sleek crest
- Body uses #ECFDF5 tint

### Technology Research (albatross)
- Thickened wing-tip curl strokes from 2px to 2.5px for readability
- Added secondary curl feathers in #E0E7FF for depth
- Added wing structure detail lines
- Body uses #EEF2FF tint, tail uses #E0E7FF

### UX Research
- Replaced passive nest-building pose with dynamic swift in rapid flight
- Removed nest, twig, and all nesting elements
- Added distinctive crescent-shaped wings (swift silhouette)
- Added forked tail characteristic of swifts
- Added motion lines behind for speed feeling
- Added rounded crest marker
- Body uses #FDF2F8 tint

### Upstreaming
- Made wind/updraft lines bolder: increased stroke-width from 1.2 to 1.8, opacity from 0.3 to 0.45
- Reduced number of lines from 6 to 3 for clarity at small sizes, oriented as updrafts
- Added broad chest highlight for power feel
- Added distinctive flat-topped crest marker
- Body uses #F0FDFA tint, tail uses #CCFBF1

### Production Feedback
- Changed from static upright perched/singing pose to dynamic mid-flight calling pose
- Added distinctive puffed throat/chest marker
- Made sound waves dramatically bolder: stroke-width increased from 1.2 to 1.8-2.2, arcs are larger, opacity increased
- Sound waves repositioned outside the bird for clarity
- Added fanned tail in #FEE2E2
- Body uses #FEF2F2 tint
