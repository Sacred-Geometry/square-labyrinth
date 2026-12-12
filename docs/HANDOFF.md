# Handoff · square-labyrinth (12 Dec 2026, after the 12 Dec notes, part 2)

## State
`index.html` is the circular's shell with the square: parapets, diagonals, colonnade tiers, styled marks, spire, canopy and program, water and fire, wind, plasma, planting, statues, inlays, images, plaque and banners, and upper walkways with five layouts and two stair styles. Ten views (Walk up after Walk the path), two sheet tabs in sections, fourteen presets plus My presets.

## This session (12 Dec owner notes, part 2)
- **Stair style** (`#stairs`: curved, labelled Straight flights · spiral where one fits) in Form after Rails, ported from the circular with the same names and constants (`spiralAt`, `spH`, `inSp`, `spWalk`, `spiralStep`, `mirSp`, `SPIRAL_D`, `SP_CORE`, `SP_N`, `SP_LAND`, `SP_TOP`, `SPIRAL_NOTE`). Old designs load straight.
- Spirals stand on the plaza for the wall tops, the lanes and the rim walk, between lane terraces, and at both promenade stairs (the north one mirrored); each top landing bridges onto its deck with a short rect. Rails (outer helix), headroom, upperHit, the build, the plan SVG, the specs and the design notes cover them.
- **Inside the labyrinth** now builds on the exact Φ plan at every ratio and on the model at 1 : 3: stair 1 is a spiral in the dead-end pocket by the third diagonal where the scissor does not fit (and always on the exact plan, or with Stair style spiral). The exact plan is lettered from its own wall ends (`innerLetters()`): ring 3 to U on its north side, a bridge across lane 3 to Z at the center room's northeast corner, ring 4 Z X W V; the spire lookout still builds at 144′. It now also builds at 89′ on the model at every ratio and on the exact plan from 1 : 6.
- Checked headless (three@0.170.0 from npm through a Playwright route): 144′, 89′ and 55′, model and exact, every ratio and tier set, and a random 260-design sample over canopies, covers, skirts, spire, sides and base levels, both stair styles: no console errors, every riser 6″ to 7″, Φ⁴ ft and the slab under every turn, nothing over a spiral, no spiral on a wall, canopy clearance, rails without gaps in numbers, Walk up climbing and returning. No outside audit this round.

## Known problems
- Inside the labyrinth stays greyed at 55′ (the pocket is a lane of about 5½′) and at 89′ on the exact plan at 1 : 3 to 1 : 5.
- A spiral needs about 14′ of rise or more (a full turn of headroom over its mid landing), so the 13′ Fibonacci tier keeps straight stairs at the plaza, as on the circular.
- Spiral stairs are not exit stairs in most codes; the note says a public build keeps a straight stair too.
- fps can't be checked here; Walk up on a phone needs a real device.
- Carried over: under a closed canopy inner keeps fewer levels; walls mode greyed below 144′, promenade greyed at 55′, spire through a closed apex, low eaves at 21′ and 34′, small-side pool and figure, Approach above eye level, no canopy sun shadow, sky fix unconfirmed on the GPU that showed it.

## 12 Dec owner notes, part 1 (done)
- Title card: "sibling site" (was "sister"); the credits say "Sibling project". The circular's title card now links back here.
- Diagnosis of "stairs don't show at 144′": Inside the labyrinth builds at 144′ on the study model at 1 : 4 and up, but is greyed on the exact Φ plan at every ratio (`innerPlan()` returns at `if (XP)`) and on the model at 1 : 3 (stair 1's scissor finds no room in the pocket by the third diagonal). On the exact plan Wall : path starts at 1 : 10/Φ, so choosing Exact always greys it.

## 12 Dec owner notes, part 2 (done)
See "This session" above.

## Next
S27 lifelike people and rendering (Sonnet · high). S18 release is still open. The outside audit for each labyrinth comes in a later step.
