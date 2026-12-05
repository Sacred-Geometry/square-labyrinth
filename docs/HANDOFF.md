# Handoff · square-labyrinth

Updated 5 Dec 2026, end of S10.

## State
`index.html` is the circular's v1.0 shell with the 144′ × 144′ × 89′ square: parapets, three diagonals, colonnade tiers (tops, sides and base level are settings), markers, spire, pyramid canopy and spire program, water and fire, wind, plasma, planting, statues, floor inlays, your own image, plaque and banner pictures. Seven views (Center is back) and Walk the path, both sheet tabs, seven named presets plus My presets, Copy/Paste JSON, Export PNG. No console errors in headless Chromium through every view, every preset and random settings.

## This session (S10)
- Center floor inlay: a 21′ disc in the inner court (`buildInlay()`), all seven inlays (sunflowers 34 · 55 and 55 · 89, Flower of Life, pentagram, nested pentagrams, rings, your own image). Center view looks down on it.
- Your own image: one upload (kept in the browser, not in the JSON) feeds the inlay, the entrance plaque and the banners. The plaque stands on the plaza north of the east opening, facing the walk in. Banner color and the Φ glyph were already in from S9.
- Presets: Default, Classic · as modeled, Four-sided pyramid, Glass pyramid, Canvas pavilion, Sunken garden, Night fire.
- Copy JSON: now also carries Night glow, the plaque inscription and the rain rate. A scripted check (51 keys, eight random designs with real change events, every preset) round-trips with no differences and no console errors. Not in the JSON on purpose: People, Labels, Plaza trees, Soft shadows, Walk speed and the uploaded picture.

## Known problems
- Approach sits above eye level (shared `maxPolarAngle` 1.54 lifts any view that looks up); the Eye level view is the level-gaze one; gold leaf posts read dark brown in low aerial light. Sunken courts have steps only.
- Canopy casts no sun shadow; opaque canvas hides the inside from the aerial views. Solar marks are hidden where a wall stands on the spot.
- The kinetic piece and the Tesla coil are scaled to the 3′ cell under the spire's cross plates, so the rotors are small. Chimes are thin and read only up close.
- Vines on the northeast faces of the diagonals sit 0.34′ off the stone, inside the rill's curb where rills are on.
- The spire hides the middle of the inlay; the Center view shows the ring round it. The plan view does not draw the plaque.
- README still says water, wind and the rest come in later steps (S17 pass).

## Next
S17 README, social preview and SEO pass (Haiku · low), then S18 release.
