# Handoff · square-labyrinth (7 Dec 2026, end of S25)

## State
`index.html` is the circular's v1.0 shell with the square: parapets, diagonals, colonnade tiers, styled marks, spire, canopy and spire program, water and fire, wind, plasma, planting, statues, inlays, images, plaque and banners. Nine views, two sheet tabs in sections, eleven named presets plus My presets, Copy/Paste JSON, Export PNG. S25 made the first load and the settings faster (see `AGENTS.md`, Speed).

## This session (S25)
Stone maps in workers and cached by key (byte-identical, 1.66× cheaper per map), grass in a worker, loader on real stages with preconnect and modulepreload, statues on idle unless shown, shader warm-up (incl. light-count variants), Building… chip, sliders build on release, Floor inlay swaps only its texture, planting built only when ticked (a default design builds 33.5k vertices, not 450k), one shadow update per change, Graphics select (Fast · Balanced · Lifelike) in Show.

Main-thread ms, base → S25, headless Chromium, software GL (render stubbed for controls; longest task, time until shown in brackets), 1× · 4× CPU:
| First load | 8693 → 7812 · 17862 → 10120 | Presets Night / Default | 1235 → 211, 1051 → 83 · 5678 → 493, 4320 → 301 |
|---|---|---|---|
| Pattern | 662 → 0 (186) · 2764 → 74 (274) | Stone | 644 → 186 (475) · 2448 → 517 (743) |
| Pillars and beams | 620 → 77 (333) · 2328 → 164 (416) | Rebuilds (canopy, sides, tiers) | 74–128 → 0–73 · 305–412 → 151–224 |

Stages (1×): modules 560 · textures 127 · monument 212 · scene 46 · stone maps 1075 · shaders 68 · first frame 1940. Tesla coil first use: 27 → 11 new shaders.

## Also, outside the step list: Exact Φ plan
New Form setting `#floorPlan` (study model default · exact Φ), preset "Exact Φ plan"; notes in AGENTS.md ("Exact Φ plan"). Not browser-tested on a real GPU; headless load, every size and ratio and every preset ran without errors. The exact plan moves some lines by a few feet (the diagonals move out so their lanes match the ring lanes); a saved design carries `floorPlan`, and older designs load on the model plan.

## Known problems
- fps can't be checked here (software GL, ~2 fps for both builds, the same before and after); 60 fps in Walk and Rain at Balanced needs a check on a real GPU.
- Only the current light counts, +1 point light and the night set are warmed (about 280 programs on Balanced; Fast skips the night set).
- Covers reported as not working: it builds in every preset and all 48 size, sides, canopy, Covers and skirt combinations, no errors, same as S22. Follow changes nothing with four rising sides and is greyed out with Open sky. Awaiting the owner's details.
- Carried over: spire through a closed apex, low eaves at 21′ and 34′, small-side pool and figure, marks' lips not in plan view, small sides' ramps and channel, diagonals off 45° away from 1 : 5, Approach above eye level, no canopy sun shadow, plan view lacks the plaque.

## Next
S26 stairs, upper walkways and Walk up (Opus · high). S18 release is still open.
