# AGENTS.md · square-labyrinth

Canonical notes for any coding agent. Claude Code reads them through CLAUDE.md. Keep this file short; `/end-session` updates it only when something durable changes. The day-to-day state lives in `docs/HANDOFF.md`.

## Project

**Square Labyrinth**: a single-file three.js rendering (`index.html`) of a 144′ × 144′ × 89′ public-park monument built on the golden ratio (144 : 89 ≈ Φ).
Live: https://sacred-geometry.github.io/square-labyrinth/ (GitHub Pages, `main`, root).

Sister site: [Sacred-Geometry/circular-labyrinth](https://github.com/Sacred-Geometry/circular-labyrinth) (89′ × 89′ × 34′), finished at v1.0 on 5 Dec 2026. Both use one page shell: the title block, the bottom dock, a side sheet with **Design** and **Plan & specs** tabs, and the same element ids, CSS and function names.

## The rebuild (ledger decision D6)

The square is rebuilt on the circular's finished page instead of porting features one at a time.

- **S5 (done)** copied circular-labyrinth's `index.html`, `statues/` and `tools/make-statues.mjs` and replaced only the square-specific parts: the golden layout constants, `buildMonument()`, `buildBase()`, `buildSite()`, trees, people, labels, the walking route, the views, the plan and specs, the design notes and the presets (Default only).
- Everything else keeps the circular's ids, CSS and function names, so a fix in one site applies to the other: presets and saved designs, materials, water, torches, wind, plasma, planting, statues, your own images, sky, Rain and Walk the path.
- The circular's ring code (`ringWall`, `buildRoof`, `colonnade`, `spokeWalls` and the rest) is still in the file but not called; it uses the circular's ring names (`RO`, `RI`, `RM`, `W`, `P`, `Q`, `XR`, `RC`, `RING_END`, `RADIAL`, `SC`), which the square does not define.
- **S6 (done)** fitted the form: tier heights, rising sides and base level. **S7 (done)** added the pyramid canopy and the spire program. **S8 (done)** fitted water, drainage, torches, floor lights and the Rain view. **S9 (done)** fitted wind, plasma, planting and statues. **S10 (done)** fitted the rest: floor inlays, your own image, the plaque, banner pictures, the Center view and the named presets.
- The old v0.1 page is in git history: `git show 34ec16d:index.html`.

## Square geometry

- Footprint 144′ × 144′, spire apex 89′. The 89 mm study model scales by about Φ ft per mm (144 ÷ 89 in plan, 89 ÷ 55 in height): `PS` and `HS`.
- Four square rings. Three parallel diagonals tie the southeast **open corner** to the center. Visitors enter through the east opening of the open corner and leave through the south opening.
- Colonnade tier tops as modeled 17′-10″ · 37′-3″ · 56′-8″ · 76′-1″ (45° faces) on the north and west sides; the south and east stay at parapet height. S6 made the tops a setting (Fibonacci sliders 13 · 21 · 34 · 55 and presets) and added all four sides, where south and east posts stand only on a wall, marker or diagonal (`carried()`). 36 columns, 19′-5″ bays. Lanes between rings 16′-2″ clear; diagonal lanes 9′-4″ to 10′-6″.
- Central spire: three stepped piers (SW, NW, NE), cross plates, apex 89′. Open-corner marker steps 3 · 5 · 8 · 13; Point B marker 5 · 8 · 13 · 21. The corner fountain runs down the open-corner marker into a pool.
- Heights (tiers, markers, spire) are measured from grade, so the apex is 89′ and 144 : 89 holds from grade at every base level. The base level (S6) moves only the walkway floor `WY`: raised plinth 3′-2⅞″ (2 mm, 2Φ, as modeled), flush, low plinth 1/Φ ft, or sunken 3′ or 6′. `PY` (parapet top) and `PT` (perimeter top) follow it; `floorAt()` gives the floor for the walk and the people. Grade is the plaza top, y 0; the lawn is 0.14 below it.
- A 233′ square plaza, built in `buildBase()` with holes for the court and the stair wells.
- **Canopy (S7).** `buildCanopy()`: a square pyramid over the whole labyrinth, base 144′, virtual apex 89′, glass on bronze ribs or tensioned canvas. The golden pitch (51.0°) would cut through the colonnades, so `canopyFit()` takes the shallowest plane through the apex that clears every tier top and the open-corner marker by 1/Φ ft; the eave sits on the footprint line. The oculus is a square of side 144 ÷ Φ⁴ (21′; its half is 72 ÷ Φ⁴ and the purlin rings are at 72 ÷ Φ, Φ², Φ³). Canvas can come down to the ground (a skirt, plinth: to the parapet), leaving the open corner and the two openings (10′ clear under a valance). Plan view hides it (`REF.roof`).
- **Spire program (S7).** `buildSpireProgram()` builds `REF.spire` (sculptural: gilded piers and a 5-turn helix; beacon: light, halo and a column of light, 8 s pulse; water: two Φ ft sheets down the piers into the well, using the shell's `M.fall` and spray; solar: noon marks for the solstices and the equinox from `solarMarks()`, which follows Latitude and the Entrance faces turn). Each toggle rebuilds only this group. The center piece (golden sphere, plasma globe, statues) is scaled to the free cell under the cross plates (`CELL`, `CELL_R`, `CELL_H`).
- **Water and fire (S8).** One section, `// ---------- water, drainage, torches and the night program (S8)`, replaces the circular's. Three rills (`rillRuns()`) run beside the northeast face of each diagonal; the reflecting channel (`channelRects()`) is a Φ² ft loop round the plaza with its inner edge 89′ from the center line, stopping 3′ short of each opening's causeway; eight spouts (`spoutSpots()`, two a tier on the north and west parapets) pour into slot drains (`slotRuns()`) along every wall foot and each diagonal's southwest face; 34 golden-angle drains (`holeSpots()`) sit round the spire. Torches and floor lights are placed by `ringSpots(k, n, ok)`, which spreads n points round tier k's square from the open corner counterclockwise and moves each to the nearest valid spot (on a wall, off the colonnade posts); torches stand on the parapet caps in the circular's three styles, Fibonacci counts a tier, six of them are point lights. The Rain view runs under the canopy oculus (`buildRain()`; its flow follows `ROUTE_OUT` out of the south opening and round the channel). The circular's drum cascade was dropped. `buildNight()` makes the torch, floor-light, drain and water groups at the end of `buildMonument()`. Water animations use the tag `'wet'`, rain `'rain'`, the spire `'spire'`.
- **Bays, wind, plasma, planting and statues (S9).** `colBays()` lists every colonnade bay that has a beam over it (tier, side, center, outward normal, posts, beam underside and top, the wall cap under it and whether a wall carries the whole bay); `bayAt(b, t, h, o)` is a point t along a bay and o out from the tier line. Everything below is built in `buildDecor()` at the end of `buildMonument()`, into groups that `setInfill()` shows or hides (banners, vines, planters and ivy always when ticked; chimes, globes and bay statues only with open colonnades; hedge and shrub walls with their infill). **Wind:** a banner Φ² × Φ⁴ ft on a rod on the outer face of every beam over a bay, four Φ × Φ³ ft ones on the ends of the spire's cross plates; a chime hangs from the beam over the middle of every bay (shorter where a plasma globe stands under it); the kinetic center piece turns its rotors and points its vane (`REF.rotors`, `REF.vane`). **Plasma:** a globe of radius 1′ (wall cap ÷ 2Φ) on the wall cap of every walled bay, in the right half of the bay when a statue takes the left; arcs as before; the Tesla coil and the large globe are center pieces, scaled to the free cell. **Statues:** 5′ figures (Fibonacci) on the Φ plinth, whose base Ø (F ÷ Φ = 3′-1″) fits the wall cap, in the left half of every walled bay facing out, shrunk where a bay is low (none under 2½′); one stands on the 13 mm open-corner block. **Planting:** vines up both lane faces of every post (to the beam, 34′ at most) and both faces of the diagonals; Φ³ ft planters on every beam; ivy along the beam tops and parapet caps; the infill menu gains Hedge walls (clipped hedge, wall cap to beam) and Shrub walls, low (5′ shrubs on the wall caps). Seasonal items are listed in `REF.seasonal`.
- **Image, inlay, plaque and presets (S10).** `buildInlay()`: a disc of 21′ (`INLAY_R` 10.5, Fibonacci 21) at the center of the inner court, a little above the floor, round the spire's piers; the textures are the circular's (`makeInlay`: sunflowers 34 · 55 and 55 · 89, Flower of Life, pentagram, nested pentagrams, rings, your own image). The Center view looks down on it. `buildPlaque()`: a Φ³ × Φ² ft plate on a 3′ raked stone on the plaza, 13′ east of the east wall and 8′ up the wall from the opening's edge, turned to face the walk in (`REF.plaque`, shown by `setInfill()`). One upload (`IMG_SRC`, kept in this browser under `phiSquare1.image`, never in the JSON) feeds the inlay, the plaque and the banners (`bannerTexture()`, Banner color and the Φ glyph as before). Named presets are in `PRESETS` (Default, Classic · as modeled, Four-sided pyramid, Glass pyramid, Canvas pavilion, Sunken garden, Night fire); each is a full design over `CFG_DEFAULT`. A design (`getConfig()`) holds every select and tick box of the Design pane, `time`, `glow`, `plaqueText` and `heights`; the view toggles (People, Labels, Plaza trees, Soft shadows) and Walk speed are not part of it. A new control must be added to `CFG_SEL`, `CFG_CHK` or `getConfig()`/`cleanConfig()`/`applyConfig()`, and to the presets' defaults.
- **Sizes (S20).** Base side (`#side`: 21 · 34 · 55 · 61.8 · 89 · 144 ft, `SIDE_STOPS`) and Wall : path (`#ratio`, the circular's `RATIOS`, default 1 : 5) are design settings (`side`, `ratio` in the JSON; missing means 144 · 1 : 5). Apex and plaza are the next Fibonacci numbers down and up. `setLayout(six, rix)` refills every plan list in place from the 144′ originals (`WALLS0`, `TIERS0` and the rest) through a per-axis piecewise map (`mx`, `my`, `mbox`): the court keeps its share, four walls (`WALL_T`) and three lanes (`LANE`) share the rest. Heights scale by `KH` (apex ÷ 89), plan offsets by `KP`. Human scale does not scale: people, steps, ramps, guards, the plaque, torches, door clearance and the parapet (`PARA`, 2Φ). Wall-cap pieces scale by `CAPK` and drop out under `CAP_MIN`. A tier gets a colonnade only if `tierLive(k)`; beams under 8′ (`BEAM_CLEAR`) stop at the posts over openings. New measures must come from these values, never 144′ literals.
- The constants live under `// ---------- golden layout` in plan feet (x east, y north): `WALLS`, `DIAGS`, `TIERS` (tops change in place, `setTops()`), `GRID`, `MARKERS`, `SPIRE`, `LIGHTS`, `WELL`, `BASIN`; the route is `ROUTE_IN` and `ROUTE_OUT`. `boxP()` places a plan box in the world (z = −y).
- The local frame has the open corner to the southeast (`BEAR0 = 135`). `turnY()` turns the world group for Entrance faces; the mirrored plan flips across the open-corner diagonal, so the corner stays put (the plan SVG uses `matrix(0 1 1 0 0 0)`).

## Ground rules

- No build step. `index.html` holds the HTML, CSS and an ES-module script. three.js 0.170.0 loads from jsDelivr through an import map. Textures are procedural (canvas). The only binaries are the compressed glTF statues in `statues/` (original, CC0) and the social preview image.
- Units are feet. World axes: x east, y up, z south. Plan angles are degrees counterclockwise from east. Everything sits in the `world` group, which rotates for the Entrance faces setting; the sun does not.
- The golden ratio leads. New measures should be Fibonacci numbers or powers of Φ where reasonable, and the specs list should say so. Write Φ in capitals (1.618); 1/Φ is 0.618.
- Design changes rebuild the `monument` group in `buildMonument()`; palette and visibility changes don't.
- Keep it fast on phones: merge geometry, instance repeats, and render only when something changes or animates.
- No study-model STLs or other print files in this repo. The old STL was removed from `main` and is purged from history in S4.
- `index.html` is large. Search it (section comments look like `// ---------- views ----------`) and read only the ranges you need. Never read it whole. The same goes for circular-labyrinth's `index.html` when you compare.

## Session loop

The owner plans work in a private ledger. Its link is at the top of every brief. One step is one session and one pull request.

- **Start:** the owner pastes `Ledger: <link>`, `/start-session S<n>` and a brief (`.claude/commands/start-session.md`).
- **End:** `/end-session` rewrites `docs/HANDOFF.md` and prints a `ledger-sync` JSON block. The owner pastes it into the ledger (`.claude/commands/end-session.md`).
- **Private steps:** the brief only points to the ledger. Read the item there with the claude-artifacts tools: `read_artifact` for the page, then `db_get` on `sq-items/S<n>`. If you can't reach it, stop and ask. Nothing from a private step goes into this repo, a commit message, a branch name or a PR.
- Step list: `docs/BUILD-PLAN.md` (public steps only). Current state: `docs/HANDOFF.md`.

## Outside audits

Outside audits and readings from NVIDIA and the OpenRouter free tier are set up for this environment. Run them at milestones (the brief says so on the last step of a phase) and before a Pages release, not every session. Use discretion: not every note is correct or relevant. Check each note against the code, fix what holds up, report real problems as new issues in `ledger-sync`, and list dismissed notes with a one-line reason. Send no private ledger content to them.

## Model and effort

The owner sets these before pasting the brief. Opus 5.5 · high: geometry, layout math, rendering architecture. Sonnet 5.5 · medium: most features and fits. Sonnet 5.5 · high: many options at once. Haiku 5.5 · low: docs and small removals.

## Uploads

Changes to two or more files from chat arrive either as a direct commit or as a zip. `.github/workflows/unpack-zip.yml` unpacks any `*.zip` pushed to the root of `main` into the repo, then deletes it.

## License

Code: MIT (`LICENSE`). Monument design and renderings: CC BY-NC 4.0. Statues: CC0 1.0.
