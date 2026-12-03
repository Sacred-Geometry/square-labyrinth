# Phi Pyramidal Square Labyrinth

A lifelike 3D architectural rendering of a **144′ × 144′ × 89′** square labyrinth, proposed as a monument for a public park. It is developed from the 89 mm *Phi Pyramidal Labyrinth* study model and the [Bronze Square Labyrinth](https://bronzesquare.wixsite.com/labyrinth) concept.

**Live site:** https://sacred-geometry.github.io/square-labyrinth/ (after GitHub Pages is turned on, see below)

> Concept visualization for discussion. Not for construction.

---

## The idea in one paragraph

A labyrinth is not a maze. It has one path and no wrong turns. Here visitors enter through the east opening of the southeast **open corner** (on the right as you face it) and leave through the south opening. The path climbs a diagonal "neck" toward the center, circles the four square rings from the inside out, and then follows a parallel diagonal "tail" to the central spire. Three near-equal parallel diagonals tie the open corner to the center. The north and west sides of every ring rise as post-and-lintel colonnades that step up toward the center like the faces of a pyramid. The south and east sides stay at parapet height, so the whole composition opens toward the entrance. 144 and 89 are consecutive Fibonacci numbers, so base ÷ height = 1.618, the golden ratio (φ).

Background on the concept: [Bronze Square Labyrinth](https://bronzesquare.wixsite.com/labyrinth) · [Three Wise Men labyrinths: Basic, Bronze, Silver and Gold](https://bronzesquare.wixsite.com/labyrinth/post/three-wise-men-labyrinths-basic-bronze-silver-and-gold)

## From study model to monument

The STL skeleton measures **89 × 89 × 55 mm**. Scaling it to 144′ × 144′ × 89′ is almost exactly a uniform enlargement by φ:

| Axis | Factor | Result |
|---|---|---|
| Plan (x, y) | 144 ÷ 89 = 1.61798 ft per mm | 89 mm → 144′-0″ |
| Height (z) | 89 ÷ 55 = 1.61818 ft per mm | 55 mm → 89′-0″ |

In other words, **1 mm of the model becomes φ feet**.

| Element | Study model | Monument |
|---|---|---|
| Footprint | 89 × 89 mm | 144′ × 144′ |
| Apex of central spire | 55 mm | 89′-0″ |
| Base plate → raised plinth | 2 mm | 3′-3″ |
| Parapet walls | 2 mm thick, 2 mm above plate | 3′-3″ thick, 3′-3″ above the walkway |
| Path lanes between rings | 10 mm | 16′-2″ clear |
| Diagonal lanes | x + y = −11.5, 0.5, 11.5 mm | 9′-4″ to 10′-6″ clear |
| Colonnade tiers (frame tops) | 11 · 23 · 35 · 47 mm | 17′-10″ · 37′-3″ · 56′-8″ · 76′-1″ |
| Columns | 36 posts, 2 mm square, 12 mm bays | 36 columns, 19′-5″ bays (24′-3″ center bay) |
| Open-corner marker | steps of 3 · 5 · 8 · 13 mm | 4′-10″ · 8′-1″ · 12′-11″ · 21′-0″ |
| Point B marker (main diagonal) | steps of 5 · 8 · 13 · 21 mm | 8′-1″ · 12′-11″ · 21′-0″ · 34′-0″ |
| Central spire | 5 mm square; piers 52–54 mm; apex 55 mm | 8′-1″ square; piers 84′-2″ to 87′-5″; apex 89′-0″ |
| Entrance and exit openings | 10 mm | 16′-2″ |
| Line-point holes in the base | twelve 2 mm squares + center well | in-ground uplights + center light well |
| Walking route | | ≈ 930 ft to the center, ≈ 1,860 ft round trip |

## How the skeleton was read

The STL is one merged, axis-aligned mesh (2,594 triangles). It was decomposed by height into walls, frames, markers and the spire:

- **Orientation (assumed).** The model's +Y axis is taken as true north, so the open corner faces southeast.
- **Tiers.** On the north and west side of each ring, posts rise from the ground to the ring's height and carry a 2 mm lintel. The south and east sides are parapet only. The rendering keeps this exactly. Columns are drawn 2.25 mm (3′-8″) square, so they stand slightly proud of the 3′-3″ wall as pilasters.
- **Diagonals.** The STL approximates the three diagonals with 1 mm stair-steps. They are drawn as straight walls on the lines x + y = −11.5, 0.5 and 11.5 mm.
- **Center.** Three stepped piers (SW, NW, NE) leave the southeast quarter open, which echoes the open corner. Cross-shaped plates sit at 4, 7, 12, 20 and 33 mm, and a cross cap with a 55 mm apex sits on top. Piers are rendered in the frame metal; plates, cap and apex are in the accent metal (gold leaf in the default palette).
- **Corner fountain.** Water runs over the Fibonacci steps of the open-corner marker and falls into a small pool in the open inside corner (the 1 mm recess in the model).
- **Added for the park (not in the STL).** Entrance and exit landings with five-riser stairs, 1:12 ramps with handrails, a 233′ square paved plaza, clipped hedges, a double allée of trees, granite benches, lamp standards and scale figures.

## Using the viewer

- **Views:** Aerial, Approach (eye level from the southeast walk), Entrance (on the entrance landing), Plan, Elevation (from the south) and **Walk the path**. The walk is a first-person tour at 5′-5″ eye height: in to the center, a pause to look up the spire, then back out through the south exit. It has 1×, 4× and 10× speed. The views can be linked directly, for example `#walk` or `#plan`.
- **Sun:** time of day from 5 am to 9:30 pm and a season (winter, equinox, summer). This is a sun study at about 38° N in solar time. After sunset the line-point uplights, center light well and plaza lamps come on.
- **Material palette:** Bronze · travertine (default), Silver · granite, Gold · white marble, Weathering steel · concrete.
- **Colonnade infill:** open (as modeled), diamond-lattice metal screens, or solid stone walls up to the lintels.
- **Toggles:** people, labels and dimensions (off by default), plaza trees, and soft-shadow ambient occlusion (heavier on the GPU).
- The title box and the settings bar can each be minimized with their ×.
- Drag to orbit, right-drag or two fingers to pan, and scroll or pinch to zoom. Esc leaves the walk.

## Repository layout

```
index.html        The whole rendering in one file: HTML, CSS and an ES-module script
README.md         This file
.github/workflows/unpack-zip.yml   Unpacks an uploaded zip into the repo
models/           Source study model (suggested: models/89mm_Phi_Pyramidal_Labyrinth.stl)
```

There is no build step. `index.html` loads three.js 0.170.0 from jsDelivr through an import map. All textures (travertine, pavers, grass, bark, leaves, bronze patina) are generated procedurally in the browser, so the repo has no image assets.

## Publishing on GitHub Pages

1. Put `index.html` and `README.md` at the root of the `main` branch.
2. In the repo, open **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, then branch `main`, folder `/ (root)`, and save.
3. After a minute the site is live at `https://sacred-geometry.github.io/square-labyrinth/`.

## Open design questions

These were assumed in v0.1 and should be confirmed before the next iteration:

1. **Orientation.** Does the open corner face southeast on the actual site?
2. **Wall concept.** Open colonnades, screens or solid walls? And should the south and east sides of each ring stay low (as in the STL) or also rise, making a full four-sided pyramid?
3. **Plinth and access.** Keep the 3′-3″ raised plinth (needs ramps, as drawn) or set the walkway flush with grade? Where the plinth edge drops more than 30″, typical building codes call for a 42″ guard, so the 3′-3″ outer parapets may need to grow by about 3″.
4. **Materials.** Which palette, or another?
5. **Site.** Which park, city and latitude? The sun study, planting and approach paths should follow the real site.
6. **Central spire.** Purely sculptural, or does it light up, hold water, carry a bell, or mark a solar alignment?
7. **Credits and license.** Confirm the author credit and pick a license (for example CC BY 4.0 for the design and MIT for the code).

## Credits

- Concept: *Bronze Square Labyrinth* by Giacomo Aureo, after the Three Wise Men labyrinths.
- Study model: *89mm Phi Pyramidal Labyrinth* (STL).
- Rendering: [three.js](https://threejs.org/) (MIT).

## License

To be decided.
