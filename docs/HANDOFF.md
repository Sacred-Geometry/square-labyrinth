# Handoff · square-labyrinth

Updated 6 Dec 2026, end of S22 (last step of phase 3).

## State
`index.html` is the circular's v1.0 shell with the square: parapets, three diagonals, colonnade tiers (tops, sides, base level, side and wall : path are settings), the styled marks, spire (or none), canopy and spire program, water and fire, wind, plasma, planting, statues, floor inlays, your own image, plaque and banner pictures. Seven views and Walk the path, both sheet tabs, eleven named presets plus My presets, Copy/Paste JSON, Export PNG.

## This session (S22)
- **Marks:** each keeps its Fibonacci cap (open corner apex ÷ Φ³ = 21′, Phi mark apex ÷ Φ² = 34′) and nothing stands past it. Corner fountain select: Stylized cascade (bronze lip, weir and clear curtain at every step, a golden-square pool of side ÷ Φ⁶ = 8′ clear of the route, eight laminar jets, lights under the water after dusk, no point light added) · As modeled · Dry. Phi mark style: Refined steps · Obelisk · As modeled. "Point B" is now "Phi mark" in the UI.
- **Corner statue:** a tick, off by default; the figure replaces the top step (13′ block + 8′ figure = 21′).
- **Materials:** pickers renamed (Stone · floors and low walls; Metal · ribs, rails and details); new Pillars and beams (metal, same as the walls, or a marble/granite/travertine/basalt/onyx veneer, joints every Φ ft on posts, beams and spire piers).
- **Canopy covers** (added at the owner's request): Follow the colonnades puts glass or canvas over the north and west faces only when only those sides rise; the south and east half is open to the sky (skirt without portals, Rain view adjusted).
- **Presets:** all name the S20–S22 keys; new Courtyard 55′, Garden 21′, Marble colonnade, Golden canvas pyramid. A preset on another side or tier set now drops `heights` (the Four-sided and Glass presets had been loading the model's heights instead of 13 · 21 · 34 · 55).
- Specs, Copy design notes and the JSON round trip cover every new control; old designs load as modeled marks, metal pillars, whole canopy.
- Phase-3 audits: NVIDIA and OpenRouter Nemotron (non-reasoning) read the marks and facing code: no issue. Heavier models (Ultra, GLM, Kimi, Gemma) truncated, timed out or were rate-limited. The half-canopy edit was not audited.

## Known problems
- The spire hiding the inlay and the small kinetic rotors apply only with the spire on; Spire: None shows the inlay whole and the center piece at full size.
- With the oculus off, a spire thicker than the walls pokes through the closed apex. At 21′ and 34′ the eave is under 8′, so the portals can't give 8′. The Entrance view stands inside the portal with canvas to the ground.
- At 21′ the cascade pool is 1′ and 0.8′ from the route; the corner figure needs 89′ or more (a 2½′ figure). The statue plinth overhangs its 13′ block by about 2″.
- The new marks' lips and veneer are not drawn in the plan view; Golden canvas pyramid hides the cascade from the aerial view.
- Carried over: small sides (ramp past the plaza, the channel meets landings, human-scale pieces look large, the plinth drops the low tiers); diagonals off 45° away from 1 : 5; Approach above eye level; no canopy sun shadow; plan view lacks the plaque.

## Next
S17 again (README and SEO, Haiku · low), then S18 release (owner).
