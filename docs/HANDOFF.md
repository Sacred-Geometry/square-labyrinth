# Handoff · square-labyrinth

Updated 5 Dec 2026, end of S7.

## State
`index.html` is the circular's v1.0 shell with the 144′ × 144′ × 89′ square: parapets, three diagonals, colonnade tiers, markers, spire, uplights, corner fountain, 233′ plaza, trees, people. Six views and Walk the path, both sheet tabs, Default preset plus My presets, Copy/Paste JSON, Export PNG. No console errors in headless Chromium (desktop and phone) with every S7 toggle on.

## This session (S7)
- Design › Canopy: open sky, glass on bronze ribs, or tensioned canvas. A pyramid over the whole square, base 144′, virtual apex 89′. The golden 51.0° pitch would cut the colonnades, so `canopyFit()` takes the shallowest plane through the apex that clears every tier top and marker by 1/Φ ft (41.5° as modeled). Square oculus 144 ÷ Φ⁴ (21′). Canvas can drop to the ground (skirt; to the parapet on the plinth), leaving the open corner and the two openings. Plan view hides it.
- Design › Spire program, four toggles that rebuild only `REF.spire`: sculptural (gilded piers, 5-turn helix), lit beacon after dusk, water spire into the light well (`M.fall`), solar marker (noon shadow of the apex on both solstices and the equinox, follows Latitude and Entrance faces).
- Center piece (sphere, plasma globe, figures, obelisk) scaled to the free cell under the cross plates. `finish` removed from keys and config; new keys `skirt`, `spSculpt`, `spBeacon`, `spWater`, `spSolar`. Specs, plan and design notes cover all of it.
- Hidden for later: S8 water, drainage, torches, floor lights, Rain view. S9 wind, sill plasma, planting, niche statues. S10 inlays, your own image, plaque, banners, Center view.

## Known problems
- Approach sits above eye level (shared `maxPolarAngle` 1.54); same on the circular. Gold leaf posts read dark brown in low aerial light. Sunken courts have steps only.
- The canopy casts no sun shadow (it stands for cloth and glass), so the interior stays lit under canvas; opaque canvas hides the inside from the aerial views.
- Solar marks are hidden where a wall stands on the spot; the winter mark is usually off the plaza (163′ at 38° N) and is listed in the specs only.
- The Entrance view looks up at the valance when the canvas comes to the ground.

## Next
S8 Fit water, drainage, torches and the night program to the square (Sonnet · high).
