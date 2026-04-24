# Design 6 "Birds Taking Flight" - v2 to v3 Changes

## Angular, Aggressive Bird Forms
- Replaced all `<ellipse>` bird bodies with angular wedge-shaped `<path>` bodies across every SVG
- Sharper wing angles throughout -- wings now use straight-line angular geometry instead of soft quadratic curves
- Bird forms now convey "full send" aggression rather than gentle elegance
- Falcon (code avatar) looks dangerous with hard-swept angular wings and lethal beak

## Silhouette Markers Doubled in Size
- All crests, forked tails, and wing-tip curls increased from 3-5 SVG units to 8-10+ units
- Triage hawk crest: was 5 units tall, now 10 units with secondary spur
- Architecture drift jagged crest: was ~3.5 units, now 8+ units with bold stroke
- Prioritization crown: was ~4 units, now 8 units with 1.2px stroke outline
- Technology research wing-tip curls: stroke-width increased from 2.5 to 3.5, curl paths lengthened
- Feature refinement tail streamers: stroke-width increased from 2/1.5 to 3/2.5
- Review double wing-bars: stroke-width increased from 1.2/0.8 to 2.5/1.8
- UX research forked tail: extended to 12 units
- All silhouette markers are now the first thing visible at 32px

## Icon Matches Avatar Visual Language
- Icon bird changed from dark-circle-with-colored-bird to colored-circle-with-white-bird treatment
- Icon background changed from `#1E293B` dark to `#0EA5E9` blue, matching avatar convention
- Icon bird rendered in white/light tones, consistent with all 10 avatars
- Icon and avatars now clearly read as the same design system

## Logo Birds Enlarged 30-40%
- All 5 flock birds in logo increased by 30-40% wingspan
- Bird 1 (largest) now has ~56-unit wingspan, up from ~42
- Birds positioned to overlap with / launch from the text area
- Angular bird shapes replace the soft curved v2 chevrons

## Sub-Visible Elements Removed
- Eliminated all 20 instances of strokes at 0.7px -- replaced with 1.5px minimum
- Eliminated all opacities below 0.4 -- minimum opacity is now 0.5
- Removed v2 speed chevrons at 0.6px/opacity 0.2 on code falcon, replaced with 1.2px/0.5 opacity
- Removed v2 head outline stroke (0.6px, opacity 0.4) from icon bird
- UX research motion lines removed (were 0.8px/opacity 0.3)
- All remaining decorative strokes are 1.2px+ and opacity 0.5+

## Avatar Centering Standardized
- Every avatar bird's visual mass is now centered at (40,40) in the 80x80 viewBox
- Standardized `translate()` positions: all use `translate(40, 38-42)` range
- Architecture drift bird recentered from `translate(44, 40)` to `translate(40, 40)`
- Production feedback bird recentered from `translate(34, 38)` to `translate(40, 40)`

## Accessibility
- Added `<title>` elements to all 12 SVGs with descriptive labels
- Icon: "Fullsend icon - bird in flight"
- Logo: "Fullsend logo with birds taking flight"
- Each avatar titled with role and bird description

## Logo Text
- Cleaned up letterform paths for `s` and `e` characters with more consistent geometry
- Tightened counter spacing for better rendering at small sizes
