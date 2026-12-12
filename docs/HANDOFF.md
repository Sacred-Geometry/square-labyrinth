# Handoff · square-labyrinth (12 Dec 2026, after S26)

## State
`index.html` is the circular's shell with the square: parapets, diagonals, colonnade tiers, styled marks, spire, canopy and program, water and fire, wind, plasma, planting, statues, inlays, images, plaque and banners, and now upper walkways. Ten views (Walk up after Walk the path), two sheet tabs in sections, twelve presets plus My presets. Phase 4 is done.

## This session (S26, D11)
- Form › Upper walkways (`#upper`: Off · On the wall tops · Over the lanes · Outer promenade) and Rails (`#rails`: single wire hand-rail at 36″, or cable guard to 42″). Decks on the beams of the rising faces (four faces with four sides, short of the open corner), stairs at human scale (7″ risers, 11″ treads, 44″ wide, a landing every 12′), rails on every open edge and both sides of every flight, decks dropped where the canopy leaves under Φ⁴ ft of headroom. Options grey out with the reason; inverted tiers grey them all.
- Walk up: the walk HUD on the stair-and-deck path, eye 5′-3″, a pause at the top deck, then down. Walk the path is unchanged.
- Plan SVG, Plan & specs (Upper walkways, Stairs, Rails), design notes, people on the decks, new preset "Stepped pyramid terraces". `upper` and `rails` are in the design JSON; old designs load Off.
- Checked headless: 144′, 89′ and 55′ × five base levels × two side sets × four tier sets × three modes, with every path on a deck, flight or the plaza, and every flight within the stair rules. Old JSON loads, every view opens, no console errors.
- Outside audit (milestone): Nemotron (NVIDIA, through OpenRouter; NVIDIA's own API is blocked here) and a second free model. Notes dismissed in the PR.

## Known problems
- Walls mode needs 36″ between rails, so it is greyed below 144′; the promenade needs 8′ under the outer beam, so it is greyed at 55′ and on low outer tiers.
- fps can't be checked here; Walk up at Balanced on a phone needs a real device.
- Carried over: spire through a closed apex, low eaves at 21′ and 34′, small-side pool and figure, marks' lips not in plan view, small sides' ramps and channel, diagonals off 45° away from 1 : 5, Approach above eye level, no canopy sun shadow, plan view lacks the plaque, sky fix unconfirmed on the GPU that showed it.

## Next
S27 lifelike people and rendering (Sonnet · high). The circular ports S26 as its S25 with the same names. S18 release is still open.
