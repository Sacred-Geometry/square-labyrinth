# Handoff · square-labyrinth

Updated 5 Dec 2026, end of S7.

## State
`index.html` is the circular's v1.0 shell with the 144′ × 144′ × 89′ square: parapets, three diagonals, colonnade tiers, Fibonacci markers, spire, uplights, corner fountain, 233′ plaza, trees and people. Six views and Walk the path, both sheet tabs, Default preset plus My presets, Copy/Paste JSON, Export PNG, design notes. No console errors in headless Chromium (desktop and phone), with every S7 toggle on.

## This session (S7)
- Design › Canopy: Open sky, Glass on bronze ribs, or Tensioned canvas. A square pyramid over the whole labyrinth, base 144′, virtual apex 89′ (144 : 89 = Φ). The golden pitch (51.0°) would cut through the colonnades and the open-corner marker, so `canopyFit()` takes the shallowest plane through the apex that clears every tier top and marker by 1/Φ ft (41.5° with the modeled tiers, eave 25′-4¾″; it follows the tier presets and sliders). Oculus: a square of side 144 ÷ Φ⁴ (21′-0⅛″), checkbox, and the spire passes through it. Glass: 4 hips, 12 rafters a face (13 bays), purlin rings at 72 ÷ Φ, Φ², Φ³. Canvas: hips and rims, plain-weave texture, glows a little from inside. Bronze canopy posts stand on the outer ring line wherever a wall, marker or diagonal carries them. Plan view hides the canopy.
- Canvas to the ground (D3): a skirt round the sides, leaving the open corner and the two openings (10′ clear under a valance). With the raised plinth it stops at the parapet. It is a vertical skirt under the pitched faces, so the envelope is still 144′ wide and 89′ high.
- Design › Spire program, four independent toggles (only `REF.spire` rebuilds): sculptural (gilded piers and a 5-turn golden helix to 57′), lit beacon (point light, halo and a column of light, 8 s pulse, after dusk), water spire (two Φ ft sheets from the SW and NE piers into the light well, which fills to a pool, using `M.fall` and the spray points), solar marker (bronze meridian and a disc for the apex's noon shadow on the summer solstice, equinox and winter solstice; follows Latitude and the Entrance faces turn).
- Design › Center piece under the spire: open floor, golden sphere and armillary, large plasma globe, three figures and the obelisk, each scaled down to the free cell under the cross plates (3′-2⅞″ square, 6′-5⅜″ clear). `buildCenter` lost the circular's medallion and chamber radius; the other pieces (spiral, fountain, flame, Tesla, kinetic) stay in the file for S8 and S9.
- `finish` (the circular's stone dome) is gone from the keys, config and presets. New config keys: `skirt`, `spSculpt`, `spBeacon`, `spWater`, `spSolar`. Old designs that name a dome roof or a removed center piece have those values ignored.
- Plan and specs: new rows Canopy, Spire program and Center piece; the plan draws the oculus and the solar marks; design notes carry the same.

## Hidden until fitted (in `<div class="later" hidden>`, builders not called)
- S8: water, drainage, torches, floor lights, Rain view. S9: wind, plasma on the sills, planting, niche statues. S10: inlays, your own image, plaque, banner image, Center view.

## Known problems
- Approach sits above eye level (shared orbit limit `maxPolarAngle` 1.54); same on the circular.
- In low aerial light the gold leaf posts read dark brown.
- Sunken courts have steps only; no step-free route (a 6′ drop needs a 72′ ramp or a lift).
- Canopy and canvas do not cast sun shadows (they stand for translucent cloth and glass), so the interior stays lit under canvas.
- Solar marks sit on the floor and are hidden where a wall stands on the spot; the winter mark falls beyond the plaza at most latitudes (163′ at 38° N) and is then listed in the specs only.
- The Entrance view looks through the east opening's valance when the canvas comes to the ground.
- The canvas, being opaque, hides the inside from the aerial views; use the Plan view or the oculus.

## Next
S8 Fit water, drainage, torches and the night program to the square (Sonnet · high).
