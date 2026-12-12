# Handoff · square-labyrinth (12 Dec 2026, after S26 round 2 and the 12 Dec notes, part 1)

## State
`index.html` is the circular's shell with the square: parapets, diagonals, colonnade tiers, styled marks, spire, canopy and program, water and fire, wind, plasma, planting, statues, inlays, images, plaque and banners, and upper walkways with five layouts. Ten views (Walk up after Walk the path), two sheet tabs in sections, fourteen presets plus My presets.

## This session (S26 round 2, D12)
- Upper walkways gains **Inside the labyrinth** (`inner`): stair 1 a scissor in the pocket beside Z–P (`DIAGS[2]`), then decks on ring 2, 3 and 4 lines (O·N·M·L, Q·R·S·T·U, Z·Y·X·W·V) joined by stairs 2 and 3 laid back along the legs and two bridges; on 144′ with the spire and the model's tiers a 4th stair and bridge reach a lookout on the cross plates. Columns where no beam carries the deck.
- **Rim walk** (`rim`, D12): a Φ⁴ ft belvedere on the outer beam when the outer tier is highest, one stair from the plaza or a switchback (`rimSwitch()`); 34′ to 144′.
- Pads and flights may now be at an angle (`fr`, `poly`); rails, headroom, upperHit, the build and the plan SVG take both. Wall tops, lanes and promenade output is identical to before.
- Presets "Climb to the center" and "Belvedere 89′"; specs, notes and Walk up's pause cover both.
- Checked headless: inner at 144′ over base levels, tier sets, sides, ratios, canopies and spire settings; rim 21′ to 144′; every view, old JSON, no console errors.

## Known problems
- Inner is greyed below 144′ (stair 1's pocket is too short) and on the exact Φ plan (other wall ends); with ratio 1 : 3 and the model's tiers it also greys. Under a closed canopy it keeps fewer levels.
- fps can't be checked here; Walk up on a phone needs a real device.
- Carried over from S26 and earlier: walls mode greyed below 144′, promenade greyed at 55′, spire through a closed apex, low eaves at 21′ and 34′, small-side pool and figure, Approach above eye level, no canopy sun shadow, sky fix unconfirmed on the GPU that showed it.

## 12 Dec owner notes, part 1 (done)
- Title card: "sibling site" (was "sister"); the credits say "Sibling project". The circular's title card now links back here.
- Diagnosis of "stairs don't show at 144′": Inside the labyrinth builds at 144′ on the study model at 1 : 4 and up, but is greyed on the exact Φ plan at every ratio (`innerPlan()` returns at `if (XP)`) and on the model at 1 : 3 (stair 1's scissor finds no room in the pocket by the third diagonal). On the exact plan Wall : path starts at 1 : 10/Φ, so choosing Exact always greys it.

## Next: 12 Dec owner notes, part 2 (Opus · high)
Port the circular's spiral stairs and use them to build Inside the labyrinth where the scissor does not fit. Read the circular's `AGENTS.md` section "Spiral stairs, inside stairs, whole-ring decks and a flat top" and its code (`spiralAt`, `spH`, `inSp`, `spWalk`, `spiralStep`, `mirSp`, `cutWell`, `jointSpan`, and the spiral parts of `railRuns`, `upperHit`, `headOK`, `buildUpper` and the plan SVG); keep the names.
1. **Stair style** `#stairs` (`curved` · `spiral`, missing means curved) in Form after Rails, in `KEYS`, `CFG_SEL`, `CFG_DEFAULT`, every preset's defaults, `applyConfig()`'s old-design default and the upper/rails change listener; disabled with Off. Same note text as the circular's `SPIRAL_NOTE`.
2. **Spirals:** same constants (`SPIRAL_D` 8′ then 4Φ ft, `SP_CORE` 1/Φ, `SP_N` 18, `SP_LAND`, `SP_TOP`). The square's pads are rects or convex polys, so the top landing's way off is a short bridge pad (`polyPad()` or an axis rect) from the spiral's edge to the deck it serves; `spiralAt()` needs only the plan center, the direction of the way off and the blocked directions. Places: the plaza stair of Wall tops, Over the lanes and the promenade (bridged in from beside the outer posts); the stair between lane terraces (against the next ring's posts); the rim walk.
3. **Inside the labyrinth with spirals:** replace stair 1's scissor with a spiral in the pocket where the scissor does not fit (1 : 3 on the model) and on the exact Φ plan (`XP`): there, find the dead-end pocket the exact plan leaves by the third diagonal (or the nearest open corner of ring 2's lane), stand a Ø 4Φ ft or 8′ spiral in it with 36″ of lane beside it, and run the ribbon (`innerRibbon()`) from where it lands. `exactPlan()` returns the walls, diagonals (`diagP` polygons) and route; letter the exact plan's points from those lists rather than the study model's ring ends (`ringEnd()` returns other places there). Drop the `if (XP)` early return only when the exact route is laid.
4. Specs (Stairs row), the design notes, the plan SVG (circle, tread lines, core) and Walk up (`spWalk()`) cover spirals; people and banners keep off them through `upperHit()`.
5. Check headless at 144′, 89′ and 55′, model and exact, every ratio, every tier set, both base levels that matter, with and without the spire and the canopies: no console errors, risers 6″ to 7″, Φ⁴ ft under every turn, Walk up climbs and returns. The outside audit for the square comes in a later step.

Not part of this step: the circular's whole-ring decks and flat top have no square counterpart asked for.

## After that
S27 lifelike people and rendering (Sonnet · high). S18 release is still open.
