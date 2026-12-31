# Handoff · square-labyrinth (22 Dec 2026, after the page audit)

## Siting note (31 Dec 2026, outside the numbered steps)
- Added: the siting note under Entrance faces and the specs row Siting, also on the circular.

## Page audit (22 Dec 2026, outside the numbered steps)
- Done: self-hosted fonts; sheet, toast and walk controls sit above the dock at any height; local seasons south of the equator (`sunDay()`); keyboard orbit (`orbitKey()`), tab arrow keys and focus return; WebGL 2, CDN and no-JavaScript fallbacks (`__labStop`); specs that went stale or misstated a measure; a Φ definition and corrected wording under More.
- Also: the plaza lamps light at night again (their line had slipped into a comment); solstice marks follow the hemisphere.
- Also: walk controls keep clear of the open sheet; share image redrawn from the current default design.
- Checked headless (software GL): every preset (no NaN, no console errors), Rain, Marks, walk, phone width, keyboard, design JSON round trip, noon sun at 42° N and 34° S, no WebGL and no JavaScript. Not checked on a real GPU or phone.

## State
`index.html` is the circular's shell with the square: parapets, diagonals, colonnade tiers, styled marks, spire, canopy and program, water and fire, wind, plasma, planting, statues, inlays, images, plaque, banners and upper walkways. Eleven views, nine sheet sections, seventeen presets plus My presets. Site and sun now has a **Background** picker.

## Owner notes, 15 Dec (outside the numbered steps)
- **Banner color picker**, ported from the Yin Yang Generator: Custom color with a swatch and hex box under Style, kept in the design JSON. Indigo is the default banner color. `colorField()` is meant for reuse: see `AGENTS.md`, "Color picker". Checked headless: pick, type, reload, JSON in and out, an old saved red, no console errors.

## Last step (S2, pre-release audit, PR 36)
- NVIDIA (nemotron-3-ultra) and OpenRouter free (same model) both answered, on the texture workers, color picker, `bgGet`/`applyBg`/`bgRefit` and `busy()`.
- Fixed: a crashed texture worker left its pending jobs unsettled, so Building… could hang; jobs now carry their worker and reject on `onerror`, and callers fall back to the page.
- Dismissed: blob URL never revoked (one pool, page lifetime); Map delete during iteration (safe in JS); `!TEXC.has(k)` (intended); cached rejected promise (chain already falls back to sync).
- Not audited this round: the upper-walkway and plan-exact geometry (too large for a free-tier excerpt).

## Earlier step (S30)
- **Background picker** (ported from the circular, same names): `#background` (City park default · Beach · Mountains · Forest · Desert · Small lake with gondolas · Indoor museum) and `#tSkyline` in Site and sun, `bgNote`. In the design JSON; old designs load as City park, no skyline. Presets Gondola lake and Museum hall.
- **Fit to the square:** every set keeps its scenery beyond the plaza's half-diagonal (`bgR()`, 165′ at 144′) and its ground has the plaza's square cut out, so a sunken court shows no ground. `bgClear()` keeps trees off the open-corner diagonal and the east and south approach lanes. The lake has a square sheet of water over the floor (`WY` + 0.2) and gondolas along `walkCurves.in`, scaled to the narrowest lane. The beach sea lies north in the local frame.
- **Museum (D13):** a hall twice the plaza's side with a skylight, a Thinker and benches; the door is in the east wall on the route in. Gallery panels stand 0.16′ off each face of every walled bay, from the cap to the beam's underside, hung with lit pictures. They leave clear what stands in a bay (I16).
- The City park is now persistent `cityRoot`/`cityNear`; `bgRefit()` rebuilds the other sets when the plaza, floor or route moves. `texJob()` runs `drawBg` in the texture workers.
- Checked headless (swiftshader): every set, all views in the museum, sunk base, mirror and turn, 21′ side, Plan view, presets, round-trip, Graphics switches. No console errors after one fix (a set freed while `compileAsync` was pending is now disposed afterwards).
- Outside audit: OpenRouter gave notes that were all undefined-identifier guesses on a partial snippet. NVIDIA returned 502 and a disconnect, so no report.

## Known problems
- Tall museum panels carry one row of pictures at eye height. The distant skyline is barely visible from the aerial view.
- Set builds take 5–15 s on software GL; not timed on a phone.
- Carried over: Inside the labyrinth greyed at 55′, spiral stairs need about 14′ of rise, the sky fix is unconfirmed on the GPU that showed the problem, branch `s28-marks-obelisk-spiral` is still on the remote.

## Next: S27 lifelike people and visualizer (name change only), then S18 release
Run the outside audits again before the release.
