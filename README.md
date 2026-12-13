# Square Labyrinth

An interactive 3D visualizer for a **144′ × 144′ × 89′** square labyrinth concept, proposed as a monument for a public park. It is developed from the 89 mm *Phi Pyramidal Labyrinth* study model and the [Bronze Square Labyrinth](https://bronzesquare.wixsite.com/labyrinth) concept.

**Live site:** https://sacred-geometry.github.io/square-labyrinth/

> Concept visualization for discussion. Not for construction.

---

## The idea in one paragraph

A labyrinth is not a maze. It has one path and no wrong turns. Here visitors enter through the east opening of the southeast **open corner** (on the right as you face it) and leave through the south opening. The path climbs a diagonal "neck" toward the center, circles the four square rings from the inside out, and then follows a parallel diagonal "tail" to the central spire. Three near-equal parallel diagonals tie the open corner to the center. The north and west sides of every ring rise as post-and-lintel colonnades that step up toward the center like the faces of a pyramid. The south and east sides stay at parapet height, so the whole composition opens toward the entrance. 144 and 89 are consecutive Fibonacci numbers, so base ÷ height ≈ 1.618, the golden ratio (Φ).

Background on the concept: [Bronze Square Labyrinth](https://bronzesquare.wixsite.com/labyrinth) · [Three Wise Men labyrinths: Basic, Bronze, Silver and Gold](https://bronzesquare.wixsite.com/labyrinth/post/three-wise-men-labyrinths-basic-bronze-silver-and-gold)

## From study model to monument

The STL skeleton measures **89 × 89 × 55 mm**. Scaling it to 144′ × 144′ × 89′ is almost exactly a uniform enlargement by Φ:

| Axis | Factor | Result |
|---|---|---|
| Plan (x, y) | 144 ÷ 89 = 1.61798 ft per mm | 89 mm → 144′-0″ |
| Height (z) | 89 ÷ 55 = 1.61818 ft per mm | 55 mm → 89′-0″ |

In other words, **1 mm of the model becomes Φ feet**.

| Element | Study model | Monument |
|---|---|---|
| Footprint | 89 × 89 mm | 144′ × 144′ |
| Apex of central spire | 55 mm | 89′-0″ |
| Base plate → raised plinth | 2 mm | 3′-2⅞″ (2Φ) |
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
- **Tiers.** On the north and west side of each ring, posts rise from the ground to the ring's height and carry a 2 mm lintel. The south and east sides are parapet only. The visualizer follows this. Columns are drawn 2.25 mm (3′-8″) square, so they stand slightly proud of the 3′-3″ wall as pilasters.
- **Diagonals.** The STL approximates the three diagonals with 1 mm stair-steps. They are drawn as straight walls on the lines x + y = −11.5, 0.5 and 11.5 mm.
- **Center.** Three stepped piers (SW, NW, NE) leave the southeast quarter open, which echoes the open corner. Cross-shaped plates sit at 4, 7, 12, 20 and 33 mm, and a cross cap with a 55 mm apex sits on top. Piers are rendered in the frame metal; plates, cap and apex are in the accent metal (gold leaf in the default palette).
- **Corner fountain.** Water runs over the Fibonacci steps of the open-corner marker and falls into a small pool in the open inside corner (the 1 mm recess in the model).
- **Added for the park (not in the STL).** Entrance and exit landings with five-riser stairs, 1:12 ramps with handrails, a 233′ square paved plaza, clipped hedges, a double allée of trees, granite benches, lamp standards and scale figures.

## Using the viewer

- **Views:** Aerial, Approach (from the southeast walk, looking up at the monument), **Eye level** (level gaze at 5′-5″ from the same spot), Entrance (on the entrance landing), Plan, Elevation (from the south) and **Walk the path**. The walk is a first-person tour at 5′-5″ eye height: in to the center, a pause to look up the spire, then back out through the south exit. It has 1×, 4× and 10× speed. The views can be linked directly, for example `#walk` or `#plan`.
- **Sun:** time of day from 5 am to 9:30 pm and a season (winter, spring, summer, autumn), in solar time at the latitude chosen in the Design sheet (38° N by default). After sunset the line-point uplights, center light well and plaza lamps come on.
- **Design sheet:** presets (Default, plus your own saved in the browser), Copy and Paste JSON, Export PNG; stone, metal and coursing pattern (gold leaf and white marble by default); which way the open corner faces (southeast by default), a mirrored plan, the latitude, and a **Background** (City park by default; beach, mountains, forest, desert, a small lake with gondolas, or an indoor museum whose colonnade bays are hung with painted pictures). Copy design notes puts the current settings and measures on the clipboard.
- **Canopy and spire:** an optional square pyramid over the whole labyrinth (glass on bronze ribs, or tensioned canvas that can carry on to the ground on its own pitch or the golden pyramid's, with gabled portals over the openings and a gap at the open corner), with an oculus of 144 ÷ Φ⁴ (21′) at the apex. The spire program has four toggles: sculptural (gilded piers and a golden helix), a lit beacon after dusk, water down the piers into the center well, and a solar marker (noon shadows of the apex on the solstices and equinox, following the latitude). The spire's piers follow the wall thickness (a slider steps them by Φ), or the spire can be left out for an open court. The center piece (golden sphere, plasma globe or a statue) is scaled to the free cell under the spire, or stands at full size in the open court.
- **Colonnade infill:** open (as modeled), diamond-lattice metal screens, or solid stone walls up to the lintels.
- **Toggles:** people, labels and dimensions (off by default), plaza trees, and soft-shadow ambient occlusion (heavier on the GPU).
- **Water and fire:** three rills beside the diagonals, a reflecting channel round the plaza, spouts on the parapets, slot drains along the walls, drains round the spire, and torches and floor lights that come on after dusk.
- **Wind, plasma, planting and statues:** banners on the beams and the spire's cross plates, chimes, plasma globes, hedge and shrub walls, vines and planters, and five-foot statues in the bays.
- **Center, inlay and plaque:** a 21′ floor inlay in the inner court (seven patterns, or your own image), and an entrance plaque with your own text.
- **Presets:** Default, Classic · as modeled, Four-sided pyramid, Glass pyramid, Canvas pavilion, Sunken garden and Night fire, plus any design you save in the browser.
- The page shares its shell with the [Circular Labyrinth](https://sacred-geometry.github.io/circular-labyrinth/), so features port between the two.
- The title box and the settings bar can each be minimized with their ×.
- Drag to orbit, right-drag or two fingers to pan, and scroll or pinch to zoom. Esc leaves the walk.

## Sister site

The [Circular Labyrinth](https://sacred-geometry.github.io/circular-labyrinth/) (89′ × 89′ × 34′, finished at v1.0) shares this page's shell, element ids and function names. Each feature is built once and ported to the other site.

## Sharing and search

The page carries Open Graph and Twitter card tags with a 1200 × 630 preview (`social/og.png`), a canonical URL, and JSON-LD describing the concept. The preview is a plain render of the default view; regenerate it if the default look changes.

## Repository layout

```
index.html        The whole visualizer in one file: HTML, CSS and an ES-module script
README.md         This file
LICENSE           MIT for the code; the design is CC BY-NC 4.0 (see below)
AGENTS.md         Notes for coding agents (CLAUDE.md points to it)
statues/          Three original statue figures as compressed glTF (CC0)
social/og.png     The 1200 × 630 social preview
tools/            make-statues.mjs, which models the statues (dev only)
docs/             BUILD-PLAN.md (the step list) and HANDOFF.md (current state)
.claude/commands/ Session commands for Claude Code
.github/workflows/unpack-zip.yml   Unpacks an uploaded zip into the repo
```

There is no build step. `index.html` loads three.js 0.170.0 from jsDelivr through an import map. All textures (stone, pavers, grass, bark, leaves, metal) are generated procedurally in the browser, so the only binaries are the statue files.

## Publishing on GitHub Pages

1. Put `index.html` and `README.md` at the root of the `main` branch.
2. In the repo, open **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, then branch `main`, folder `/ (root)`, and save.
3. After a minute the site is live at `https://sacred-geometry.github.io/square-labyrinth/`.

## Design decisions

The v0.1 open questions are answered. The answers arrive with the rebuild on the [circular labyrinth's](https://github.com/Sacred-Geometry/circular-labyrinth) finished page, which brings its Design sheet and element libraries to the square.

1. **Orientation.** Southeast by default, with an *Entrance faces* setting to turn it toward a real site.
2. **Rising sides.** North and west as modeled, or all four sides as a full stepped pyramid, chosen with a toggle.
3. **Plinth and access.** A choice of the 3′-3″ raised plinth (with a 42″ guard), a walkway flush with grade, a low plinth of 1/Φ ft (7⅜″), or a sunken walkway with steps down 3′ or 6′. An optional canvas pyramid face can meet the ground so the proportions stay golden.
4. **Materials.** The page opens on gold leaf and white marble; every other palette stays available.
5. **Site.** Not chosen yet. The latitude setting follows the site once there is one.
6. **Central spire.** Sculptural, a lit beacon at night, a water spire, and a solar marker, each with its own toggle.
7. **License.** CC BY-NC 4.0 for the design, MIT for the code.

## Credits

- Concept: *Bronze Square Labyrinth* by Giacomo Aureo, after the Three Wise Men labyrinths.
- Study model: *89mm Phi Pyramidal Labyrinth* (STL).
- 3D engine: [three.js](https://threejs.org/) (MIT).

## License

- **Code** (`index.html`, `tools/`): [MIT](LICENSE).
- **Monument design and renderings** (layout, proportions, drawings and images): [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Share and adapt with credit, not for commercial use.
