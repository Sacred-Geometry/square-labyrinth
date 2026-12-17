# Handoff · square-labyrinth (17 Dec 2026, after S17 again)

## State
`index.html` is the circular's shell with the square: a golden-ratio monument, 144′ × 144′ × 89′ by default, with a base side from 21′ to 144′ and wall : path set in Form. It has colonnade tiers, an optional spire and canopy (glass or canvas, down to grade), water and fire, wind, plasma, planting, statues, inlays, images, upper walkways with stairs and Walk up, the Marks view (golden spiral cascade, obelisk Phi mark), pillar facing in stone, Graphics (Fast, Balanced, Lifelike) and a Background picker. Thirteen views in the dock, nine sheet sections, the presets and My presets.

## This session (S17 again)
- Meta, Open Graph, Twitter and JSON-LD text: default size and the 21′–144′ range; "lifelike" dropped from the 3D description.
- Plan & specs, About: the spire and canopy options, upper walkways, Graphics and Marks.
- README rewritten for size, wall : path, the new views, facing, walkways, marks, Graphics and the full preset list.
- `social/og.png` re-rendered headless from the current default (clean, no interface).
- PR #35 squash-merged to `main` (no CI is configured on the repo). Work was on `claude/sharp-johnson-fsjcvr`, not an `s17-` branch.

## Known problems
- Lifelike people are not built yet (S27). The page's people are still scale figures.
- The page has no favicon, so each load logs a `/favicon.ico` 404. Harmless; the page itself logs no errors.
- Carried over: tall museum panels show one row of pictures; the distant skyline is faint from the aerial view; the circular's `bgGet` has the same compile-vs-dispose race; set builds take 5–15 s on software GL; the sky fix is unconfirmed on the GPU that showed the problem.

## Next: S27 lifelike people and rendering (Sonnet · high)
Then S18 release. Run the outside audits before the release.
