# Handoff · square-labyrinth

Updated 5 Dec 2026, end of S17.

## State
`index.html` is the circular's v1.0 shell with the 144′ × 144′ × 89′ square: parapets, three diagonals, colonnade tiers (tops, sides and base level are settings), markers, spire, pyramid canopy and spire program, water and fire, wind, plasma, planting, statues, floor inlays, your own image, plaque and banner pictures. Seven views plus Walk the path, seven named presets plus My presets, Copy/Paste JSON, Export PNG.

## This session (S17)
- README rewritten for the rebuilt site: viewer section, water, wind, planting and statues, sister site linked, plinth figure aligned with AGENTS.md.
- `social/og.png`: 1200 × 630 render of the default aerial view, panels hidden.
- Open Graph image with alt text, `summary_large_image` Twitter card, JSON-LD gains `image`, `about`, `relatedLink`, `inLanguage`.
- PR #11 merged (squash dccb976).

## Known problems
- Approach sits above eye level (shared `maxPolarAngle` 1.54); gold leaf posts read dark brown in low aerial light. Sunken courts have steps only.
- Canopy casts no sun shadow; opaque canvas hides the inside from aerial views.
- Kinetic piece and Tesla coil are small (3′ center cell); chimes read only up close.
- Vines on the northeast diagonal faces sit 0.34′ off the stone, inside the rill curb where rills are on.
- Plan view does not draw the plaque.
- og.png is 1.4 MB; recompress if social scrapers are slow.
- Not checked over HTTP: a local server was blocked in S17, so statue GLBs failed under `file://` (CORS only).

## Next
S18 Release v1.0 on GitHub Pages (owner).
