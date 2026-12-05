# Handoff · square-labyrinth

Updated 5 Dec 2026, end of S6.

## State
`index.html` is the circular's v1.0 shell with the 144′ × 144′ × 89′ square: parapets, three diagonals, colonnade tiers, Fibonacci markers, spire, uplights, corner fountain, 233′ plaza, trees and people. Six views and Walk the path, both sheet tabs, Default preset plus My presets, Copy/Paste JSON, Export PNG, design notes. No console errors in headless Chromium (desktop and phone).

## This session (S6)
- Design › Form: tier heights (presets: rising as modeled, rising Fibonacci, inverted as modeled, inverted Fibonacci, level 34′, custom; sliders snap to 13 · 21 · 34 · 55), rising sides (north and west, or all four), base level (plinth 2Φ, flush, low plinth 1/Φ, sunken 3′ or 6′).
- Heights are measured from grade: the apex is always 89′ and 144 : 89 holds from grade; the floor-to-apex ratio is in the Base level note and the specs. `WY` (floor), `PY`, `PT` are now variables; `floorAt()` feeds the walk and the people.
- Four sides: south and east posts only where a wall, marker or diagonal carries them (`carried()`); beams bridge the openings and leave the open corner open (ring 2's corner stays open).
- Plinth gained 42″ guards; sunken courts have steps 7⅕″ on 13″ between cheeks, a 7⅜″ curb and 42″ guards. The plaza moved into `buildBase()` with holes; the lawn sits 0.14′ below grade.
- Removed the circular's hidden base diameter, wall : path and ring heights. Wall : path does not fit: everything shares the 2 mm module and the 19′-5″ bay.

## Hidden until fitted (in `<div class="later" hidden>`, builders not called)
- S7: roof and dome finish, oculus, center piece, niche statues (to become the pyramid canopy and spire program).
- S8: water, drainage, torches, floor lights, Rain view. S9: wind, plasma, planting, statues. S10: inlays, your own image, plaque, banner image, Center view.

## Known problems
- Approach sits above eye level (shared orbit limit `maxPolarAngle` 1.54); same on the circular.
- In low aerial light the gold leaf posts read dark brown.
- Sunken courts have steps only; no step-free route (a 6′ drop needs a 72′ ramp or a lift).

## Next
S7 Pyramid canopy (glass or canvas) and the spire program (Sonnet · high).
