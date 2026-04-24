# Design 2 "The Signal" - v1 to v2 Changes

## Icon (icon.svg)
- Simplified waveform from 30+ bezier control points down to 6 clean peaks
- Waveform now has increasing amplitude left-to-right, conveying "full send" energy building to a climax
- Removed broadcast arcs (reception motif) and replaced with burst lines radiating from the final peak (transmission motif)
- All elements now above minimum opacity/stroke thresholds

## Logo (logo.svg)
- Replaced complex 30+ point rolling wave with 5-peak signature waveform matching the icon's shape language
- Waveform pushed fully below text baseline so it no longer competes with the wordmark
- Wave amplitude increases left-to-right with gradient opacity (faint on left, bold on right) reinforcing transmission direction
- Removed sub-pixel signal dot rings (0.5 stroke-width, 0.2 opacity) and replaced with clean burst accent lines
- Removed second decorative wave path that added visual noise

## Shared Design Language
- Icon and logo now share the same "signature waveform" shape: increasing-amplitude peaks with a burst at the right edge
- Unified motif reads as transmission/sending rather than monitoring/reception
- All avatars incorporate increasing-amplitude-left-to-right waveform energy where applicable

## Avatar: Architecture Drift
- Removed wispy oscillation overlay (1.5px, 0.6 opacity dual-path approach was too complex)
- Consolidated to one bold drifting waveform (3px stroke) with increasing amplitude showing progressive deviation
- Removed tiny delta symbol (1.5px, 0.4 opacity) - below visibility threshold
- Drift arrow made bolder (2.5px stroke, 0.8 opacity)
- Element count reduced from 4 to 3

## Avatar: Code
- Square wave now has increasing amplitude left-to-right (4 steps getting taller) instead of uniform height
- Removed opacity-0 circles (dead code: cx 30, 42, 60 had opacity="0")
- Remaining indicator dots enlarged to r=2 and normalized to uniform 0.5 opacity
- Stroke increased to 3px for boldness

## Avatar: Feature Refinement
- Removed degenerate paths (A-to-B-to-A zero-area transition zone paths at lines 8-9 of v1)
- Removed convergence lines below 0.3 opacity
- Replaced with bold chevron funnel (2.5px stroke) as the transition element
- Rough input wave made bolder (2.5px from 1.5px)
- Output wave now has increasing amplitude, ends with strong peak
- Background color changed from #CA8A04 (dull yellow-700) to #D97706 (amber-600) for consistent saturation
- Removed sparkle accent (too decorative, not waveform-related)

## Avatar: Prioritization
- Replaced thin stroke-only peaked paths with bold filled rounded bars - one dominant shape per bar
- Bars are clearly distinct with graduated opacity showing priority ranking
- Removed tiny peak dots (r=1.5) in favor of the bars themselves carrying visual weight
- Baseline made bolder (1.5px from 1px)
- Passes 5-word test: "ranked signal bars by priority"

## Avatar: Production Feedback
- Removed all sub-pixel elements: glow circles (0.15 opacity) and monitor dots (0.3 opacity) eliminated
- Consolidated from 3 element types to 2: bold ECG waveform + alert dots on peaks
- Stroke increased to 3px
- Alert dots enlarged and made more visible (r=3, opacity 0.6)
- Passes 5-word test: "heartbeat pulse with alert peaks"

## Avatar: Review
- Filter gate bars changed from stroke-only to filled rectangles for boldness
- Gate horizontal lines increased to 2px stroke
- Output wave given increasing amplitude ending in a strong peak
- Checkmark accent removed (not part of waveform language)
- Input wave stroke increased to 2.5px
- All elements above 0.3 opacity minimum

## Avatar: Technology Research
- Removed third radar ring (0.1 opacity - invisible)
- Remaining two rings increased from 1px to 1.5px stroke, opacity raised to 0.35
- Removed scan wave at bottom (0.3 opacity, 1.5px - too wispy)
- Removed two signal blips below 0.35 opacity
- Radar sweep line increased to 3px stroke
- Center dot enlarged to r=3
- Remaining blips enlarged and made bolder
- Element count reduced from 7 to 5
- Passes 5-word test: "radar sweep detecting signal blips"

## Avatar: Triage
- Split point dot enlarged from r=2 to r=3 for prominence
- All three channel paths increased to 2.5px stroke
- Channel paths simplified to clean curves (removed small oscillations on each channel)
- End dots enlarged to r=3 with 0.8 opacity
- Input wave made bolder with increasing amplitude
- Passes 5-word test: "signal splitting into three channels"

## Avatar: Upstreaming
- Removed all background stream lines (4 paths at 0.15 opacity - below threshold)
- Main upward signal now has increasing lateral amplitude (wider oscillation as it rises)
- Arrow increased to 3px stroke
- Added transmission burst lines at arrow tip
- Removed small pulse dots (r=1.5, 0.5 opacity)
- Element count reduced from 8 to 3
- Passes 5-word test: "signal transmitting forcefully upward"

## Avatar: UX Research
- Completely redesigned: replaced abstract face-profile waveform with bold eye/lens shape
- Eye formed from two waveform arcs (upper and lower) creating an observation motif
- Added iris ring and pupil dot as the central focal element
- Removed signal-from-head arcs (0.25-0.6 opacity range, too wispy)
- All strokes at 2.5-3px, all elements fully visible
- Passes 5-word test: "observing eye made from waveforms"

## Global Changes
- All sub-pixel elements removed: no opacity below 0.3, no stroke-width below 1.5
- Avatar palette normalized: #CA8A04 replaced with #D97706 for consistent saturation across the set
- Every avatar reduced to 3-4 dominant visual elements (was 4-8 in v1)
- Dead SVG code eliminated (zero-area paths, opacity-0 elements)
- All waveforms reframed from "monitoring/reception" to "transmission/sending" energy
