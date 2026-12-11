# Handoff · square-labyrinth (11 Dec 2026, owner notes, outside the step list)

## State
`index.html` is the circular's shell with the square: parapets, diagonals, colonnade tiers, styled marks, spire, canopy and program, water and fire, wind, plasma, planting, statues, inlays, images, plaque and banners. Nine views, two sheet tabs in sections, eleven presets plus My presets. S25 made the load faster (see `AGENTS.md`, Speed).

## This session (11 Dec owner notes)
- Top-right black blocks (both sites, second pass): the first fix (sheet blur, layers) was a guess and the glitch stayed. The screenshot shows black at sky depth, behind the far hills, with a straight vertical edge and a regular dash pattern of surviving sky pixels. That is the Sky box: Sky.js puts every vertex on the far plane (`z = w`), its side faces straddle the camera plane, and on some GPUs stretches of it drop out and show the clear colour. Now the sky is a 64 × 32 sphere (small triangles only), its depth is `w * 0.99999`, and the clear colour follows the fog (`updateSun()`), so a miss shows haze, never black. Pixel-identical on software GL (12 sky shots, 5 views). Still needs a look on the real GPU where it happened. The earlier CSS changes stay (harmless).
- Four sides, inverted: posts and beams now reach the end of every wall on the south and east sides (`sideOn()`); the exact plan's ring corners were missing a square and are filled.
- Exact Φ plan: the three diagonal walls meet the center room, ring 1, ring 2 and the Phi mark in one mitre (`diagP`); Exact starts at Wall : path 1 : 10/Φ.
- `docs/exact-phi-plan.svg` and `.png`: the 144′ plan, black outlines on white.
- New steps S29 (ivy canvas roof on wooden trusses) and S30 (background picker) in `BUILD-PLAN.md`.
Checked headless (software GL): both plans, four sides, inverted, several sizes and ratios, no console errors; ratio switch tested.

## Known problems
- fps can't be checked here; 60 fps in Walk and Rain at Balanced needs a real GPU. Covers (Follow) awaits the owner's details.
- Exact plan: a 54′ lintel spans the east side of ring 1 between its free wall end and the diagonal (as modeled for open lanes).
- Carried over: spire through a closed apex, low eaves at 21′ and 34′, small-side pool and figure, marks' lips not in plan view, small sides' ramps and channel, diagonals off 45° away from 1 : 5, Approach above eye level, no canopy sun shadow, plan view lacks the plaque.

## Next
S26 stairs, upper walkways and Walk up (Opus · high), built here first; then S27, S28, S29, S30. S18 release is still open.
