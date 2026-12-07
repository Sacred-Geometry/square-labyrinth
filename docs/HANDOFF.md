# Handoff · square-labyrinth

Updated 7 Dec 2026, end of S25.

## State
`index.html` is the circular's v1.0 shell with the square: parapets, diagonals, colonnade tiers, styled marks, spire, canopy and spire program, water and fire, wind, plasma, planting, statues, inlays, images, plaque and banners. Nine views, two sheet tabs in sections, eleven named presets plus My presets, Copy/Paste JSON, Export PNG. S25 made the first load and the settings faster (see `AGENTS.md`, Speed).

## This session (S25)
Stone maps in workers and cached by key (byte-identical, 1.66× cheaper per map), grass in a worker, loader on real stages with preconnect and modulepreload, statues on idle unless shown, shader warm-up (incl. light-count variants), Building… chip, sliders build on release, Floor inlay swaps only its texture, planting built only when ticked (a default design builds 33.5k vertices, not 450k), one shadow update per change, Graphics select (Fast · Balanced · Lifelike) in Show.

Main-thread work (ms), headless Chromium, software GL, render stubbed for the controls · base → S25 (longest task; time until done in brackets where the work waits on workers):
| | 1× | 4× CPU |
|---|---|---|
| First load (ready, real render) | 8693 → 7812 | 17862 → 10120 |
| Preset Night fire | 1235 → 211 | 5678 → 493 |
| Preset Default | 1051 → 83 | 4320 → 301 |
| Coursing pattern | 662 → 0 (186) | 2764 → 74 (274) |
| Stone | 644 → 186 (475) | 2448 → 517 (743) |
| Pillars and beams | 620 → 77 (333) | 2328 → 164 (416) |
| Tier set · Base level | 104 → 0 · 128 → 0 | 305 → 173 · 328 → 151 |
| Canopy · Covers · Rising sides | 90 → 72 · 74 → 73 · 80 → 59 | 351 → 160 · 355 → 208 · 412 → 224 |
Load stages (1×): modules 560 · textures 127 · monument 212 · scene 46 · stone maps 1075 · shaders 68 · first frame 1940. First use of the Tesla coil: 27 → 11 new shaders.

## Known problems
- fps can't be checked here (software GL, ~2 fps for both builds, the same before and after); 60 fps in Walk and Rain at Balanced needs a check on a real GPU.
- The night set's shaders are warmed only for the current torch count and spire; other light counts still compile on first use. Warm-up holds about 280 programs on Balanced (Fast skips the night set).
- Covers was reported as not working; in tests it builds in every preset and in all 48 size, sides, canopy, Covers and skirt combinations, with no errors, and matches S22. Follow does nothing with four rising sides (by design) and Covers is greyed out with Open sky. Waiting on the owner for what they see.
- Carried over: spire through a closed apex, low eaves at 21′ and 34′, small-side pool and figure, marks' lips not in plan view, small sides' ramps and channel, diagonals off 45° away from 1 : 5, Approach above eye level, no canopy sun shadow, plan view lacks the plaque.

## Next
S26 stairs, upper walkways and Walk up (Opus · high). S18 release is still open.
