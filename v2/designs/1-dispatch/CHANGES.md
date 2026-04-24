# Design 1 "The Dispatch" - v1 to v2 Changes

## Icon
- Replaced double-chevron (front + back at 50% opacity) with a single bold, aggressive forward arrow/chevron
- Changed chevron fill from low-contrast blue-on-navy (#2563EB on #1E3A5F) to white on dark navy for dramatically increased contrast
- Removed all three speed lines (sub-pixel at 16px, invisible at small sizes)
- Background color adjusted to deeper navy (#1A2744) to maximize contrast with white mark
- Arrow shape redesigned to feel "full send" -- bold, committed, pointed -- not a fast-forward button

## Logo
- Removed two of three competing arrow motifs: eliminated accent arrow launching from the 'd' and the two smaller speed lines below text
- Kept one bold chevron mark to the left of the wordmark
- Upgraded font weight from 800 to 900 and increased font size from 48 to 52 for more prominent text
- Changed font stack from system-ui to 'Inter', 'Helvetica Neue', Arial for more robust cross-platform rendering
- Tightened letter-spacing from -1 to -1.5 for bolder feel
- Replaced three graduated speed lines with a single strong underline accent
- Background navy updated to #1A2744 for consistency with icon

## Avatars - Global Changes
- Normalized visual complexity: all avatars now target 3-4 elements max
- Changed architecture-drift color from #7C3AED to #6D28D9 to clearly differentiate from upstreaming (#8B5CF6)
- Enforced consistent arrow/dispatch motif in every avatar
- Removed all sub-pixel elements and low-opacity decorative marks

## Avatar-Specific Changes
- **triage**: Converted from stroked funnel to filled shapes; made arrow and funnel bolder; added funnel output line; removed stroke outline approach for cleaner small-size rendering
- **code**: Simplified to brackets + integrated dispatch arrow tip; removed separate arrow line and duplicate polyline; increased stroke width to 3.5 for better small-size visibility
- **review**: Kept magnifying glass + checkmark + arrow handle; replaced small arrow tip polyline with solid filled triangle for clarity
- **architecture-drift**: Reduced from 7 elements (compass circle, filled needle, open needle, two deviation marks, drift arrow path, drift arrow corner) to 3 elements (compass ring, needle arrow, drift arrow); removed all rotation transforms; removed opacity marks
- **prioritization**: Reduced from 4 bars + arrow + 2 speed lines to 3 bars + dispatch arrow; removed sub-pixel speed line rectangles at 0.3/0.5 opacity
- **feature-refinement**: Kept iteration loop + diamond + arrowhead (already 3 elements); cleaned up path definition
- **technology-research**: Eliminated rotation transforms on rect and ellipse (replaced with direct coordinate shapes); simplified from telescope-with-tripod (5 elements with complex transforms) to 3 clean elements: arrow-shaped body, lens circle, sparkle cross
- **ux-research**: Reduced from 6 elements (head, body, arrow triangle, arrow rect, 3 insight lines) to 3 elements (head, body, dispatch arrow); removed all partial-opacity insight lines
- **upstreaming**: Simplified from 6 elements (line, arrow polygon, two branch paths, two branch dots) to 3 elements (bold arrow, two branch curves); removed small dot circles
- **production-feedback**: Fixed overlapping polygons (two separate triangles forming arrow tip replaced with single solid triangle); simplified feedback return arc from partial-opacity path+polyline to full-opacity path+solid arrowhead; removed redundant polygon overlap
