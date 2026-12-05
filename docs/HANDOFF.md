# Handoff · square-labyrinth

Updated 5 Dec 2026, end of S5.

## State
`index.html` is the circular's v1.0 page (2,919 lines) with the square swapped in: the 144′ × 144′ × 89′ monument (parapets, three diagonals, north and west colonnade tiers, Fibonacci markers, spire, uplights, corner fountain), the 3′-2⅞″ plinth with stairs and ramps, the 233′ plaza, trees and people. Six views and Walk the path, both sheet tabs, Default preset plus My presets, Copy/Paste JSON, Export PNG, Copy design notes (square measures). Opens on gold leaf and white marble, open corner to the southeast, 38° N. No console errors in headless Chromium (desktop and phone).

## This session (S5)
- Copied `index.html`, `statues/` and `tools/make-statues.mjs` from circular-labyrinth `main` (e583817) and replaced the layout constants, monument, base, site, trees, people, labels, route, views, plan, specs, notes and presets. Storage keys are `phiSquare1*`; designs carry `app: phi-square-labyrinth`.
- Entrance faces turns the world (`turnY()`, `BEAR0 = 135`); the mirrored plan flips across the open-corner diagonal. Specs name the in and out openings for any setting.
- v0.1 is in history: `git show 34ec16d:index.html`.

## Hidden until fitted (in `<div class="later" hidden>`, builders not called)
- S6/S7 Form: base diameter, wall : path, wall profile and ring heights, roof, dome finish, oculus, center piece, niche statues.
- S8: Water (rills, reflecting ring, spouts, cascade), drainage, torches (style, color, count, dusk sequence, Play the dusk program), floor lights; the Rain view.
- S9: Wind (banners, chimes, direction, strength, color), plasma (arcs, globes), planting (ivy, vines, planters, shrub walls), statues.
- S10: floor inlays, your own image, entrance plaque, banner image; the Center view.
- Dock infill: Greek colonnade, hedge and shrub walls (hidden options).

## Known problems
- Approach sits above eye level: the shared orbit limit (`maxPolarAngle` 1.54) lifts any camera that looks up. Same on the circular.
- In low aerial light the gold leaf posts read dark brown (environment reflection on large metal faces).

## Next
S6 Square form: tier heights, rising sides and base level (Opus · high).
