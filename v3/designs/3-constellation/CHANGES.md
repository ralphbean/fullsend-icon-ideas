# Design 3 "The Constellation" - v2 to v3 Changes

## Critical Fixes

- **Logo: removed arbitrary bottom momentum line.** The 258px diagonal slash from (32,88) to (290,75) has been replaced with a subtle curved accent path `Q` curve centered under the text, much less visually jarring.
- **Icon: forward arrow is now bold and urgent.** Arrow tip extended from x=78 to x=88, stroke-width increased from 2 to 3, opacity raised from 0.6 to 0.85, tip node enlarged from r=3 to r=5. The arrow is now the most energetic element in the icon.
- **Violet/purple avatar color collision resolved.** `avatar-ux-research` shifted from #8B5CF6 to indigo #6366F1. `avatar-technology-research` shifted from #A855F7 to warm magenta #D946EF. The two colors are now clearly distinguishable.
- **Logo text converted to path elements.** Replaced `<text>` element using system-ui font with hand-drawn `<path>` letterforms for "fullsend", ensuring consistent rendering without font dependencies.
- **Icon glow circles rebalanced.** Added a fourth glow circle at the arrow tip (cx=88, cy=38, r=9). All four glow radii normalized to r=8.5-9 range for visual consistency.
- **Avatars: added unifying "star node" signature.** Every avatar now features a 4-pointed star-burst treatment on its largest node: two crossed lines (vertical + horizontal) extending through the node, plus a faint outer glow ring. This ties the entire avatar family together with a shared constellation identity.
- **Namespaced all gradient IDs with "c3-" prefix.** `bgGrad` became `c3-bgGrad`, `iconBg` became `c3-iconBg`. Prevents collisions when multiple designs are embedded in the same page.
- **Standardized arrowheads across all files.** All arrowhead tips now use consistent stroke-width (1.5-2), stroke-linecap="round", and similar angular spread for a uniform look across triage, upstreaming, prioritization, production-feedback, and technology-research avatars.

## Design Direction

- The F mark in the icon now feels URGENT - the arrow shoots far right with bold weight and a prominent tip node.
- Every avatar carries the star-node signature (crossed lines + glow ring on the largest node), creating instant family recognition.
- The overall feel is bold, energetic, and instantly recognizable as part of the Constellation design family.
