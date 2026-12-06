# Handoff · square-labyrinth

Updated 6 Dec 2026, end of S20.

## State
`index.html` is the circular's v1.0 shell with the square: parapets, three diagonals, colonnade tiers (tops, sides and base level are settings), markers, spire, pyramid canopy and spire program, water and fire, wind, plasma, planting, statues, floor inlays, your own image, plaque and banner pictures. Seven views and Walk the path, both sheet tabs, seven named presets plus My presets, Copy/Paste JSON, Export PNG. Since S20 the monument comes in six sizes and nine wall : path ratios.

## This session (S20)
- Form gains **Base side** (21 · 34 · 55 · 61.8 · 89 · 144 ft, default 144) and **Wall : path** (the circular's stops, default 1 : 5). Apex and plaza are the next Fibonacci numbers down and up. `side` and `ratio` are in the design JSON; older designs load as 144′ · 1 : 5.
- `setLayout()` derives every plan list from the 144′ originals (see AGENTS.md, Sizes). Heights scale with the apex; human scale stays fixed; wall-cap pieces scale with the cap and drop out under 1′; beams under 8′ stop at the posts over openings.
- Plan & specs and design notes give side, apex, ratio, wall and lane widths and flag lanes under 36″. Build plan gained S20 to S22 and the S17 re-run.
- Checked headless: every side at 1 : 3, 1 : 5 and 1 : 8, and all presets at 21′ and 61.8′, with no console errors and a working walk. 144′ · 1 : 5 matches the old page (walk 929.36 ft in).

## Known problems
- Small sides: the 1:12 ramp runs straight out about 39′, past the plaza; the reflecting channel can meet the landings; torches, guards and steps look large (human scale, by design); on the raised plinth the lowest tiers lose their colonnade.
- At 144′ the Four-sided and Glass pyramid presets now cut their beams over the south and east openings (13′ tier, 8′ rule).
- Away from 1 : 5 the diagonals are no longer exactly 45°.
- Carried over: Approach sits above eye level; canopy casts no sun shadow; kinetic piece small under the cross plates; plan view does not draw the plaque.

## Next
S21 Spire that follows the walls, a no-spire option and canvas to the ground on the slope (Opus · high), then S22, the S17 re-run and S18.
