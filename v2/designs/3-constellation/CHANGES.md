# Design 3 "The Constellation" - v1 to v2 Changes

## Logo
- Removed all cross-connections (4 lines that sliced through text area)
- Removed the upper and lower constellation arcs that crowded the center
- Relocated constellation nodes to 4 corner clusters, well clear of the text
- Increased font-size from 38px to 44px with wider letter-spacing (2 to 3)
- Reduced total node count from 13 to 10, placed exclusively in corners
- Increased stroke-width from 0.5-1px to 2px throughout
- Added a subtle forward-momentum line connecting bottom corners
- Increased node radii (up to r=4) for bolder presence

## Icon ("F" mark)
- Redesigned the "F" to be unmistakable: vertical stroke is a single bold line (stroke-width 3), not a wiggly path through offset nodes
- Removed all decorative branches that broke the letterform
- Made the vertical, top-bar, and mid-bar strokes cleanly orthogonal so the "F" reads instantly
- Added a forward-momentum arrow extending from the middle bar
- Increased key node sizes to r=5-6 for the structural corners of the F
- Centered the F better in the viewport (vertical stroke at x=28, balanced with bars extending right)
- Increased glow radii on corner nodes for emphasis

## Avatar visual variety (all avatars)
- Dramatically varied node sizes across avatars (r=1.5 tiny to r=6 large)
- Varied stroke-widths from 0.8 to 3px across and within avatars
- Varied density: UX-research uses 9 sparse nodes; Code uses 23 dense nodes
- Each avatar is now instantly distinguishable by silhouette/texture, not just color
- Increased overall stroke-widths to 2-3px for primary lines (was 1-1.2px)
- Increased stroke-opacity to 0.75-0.95 for key lines (was 0.4-0.8)
- Added directional arrowheads on triage, upstreaming, and production-feedback avatars

## Architecture-drift avatar
- Replaced the two overlaid grids (4px offset = blur) with a single clean constellation
- Added 2 nodes pulled away from their original positions, connected by dashed lines
- Ghost outlines show where nodes originally sat (small, faded circles)
- Dashed connection between drifted nodes shows the broken/strained relationship

## Color fixes
- Changed architecture-drift from #EF4444 (red, too close to rose) to #DC2626 (darker red, clearly distinct)
- Changed ux-research from #F97316 (orange, too close to amber/triage) to #8B5CF6 (violet, fully distinct)
- Changed production-feedback from #E11D48 (rose, too close to red) to #0891B2 (dark cyan, fully distinct)

## Duplicate SVG elements
- Removed duplicate dish-rim line in technology-research (line from (15,30) to (25,42) was defined twice)
- Removed duplicate highlighted lines in review that repeated connections already in the base network

## Overall design direction
- Injected energy: thicker strokes, bolder nodes, higher contrast throughout
- Added arrowheads/directional cues on triage (outgoing sorts), upstreaming (upward merge), technology-research (signal rays), and production-feedback (loop direction)
- Each avatar now has a clearly different visual texture and density
- Constellation feels dynamic and purposeful rather than wispy
