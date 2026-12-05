# AGENTS.md · square-labyrinth

Canonical notes for any coding agent. Claude Code reads them through CLAUDE.md. Keep this file short; `/end-session` updates it only when something durable changes. The day-to-day state lives in `docs/HANDOFF.md`.

## Project

**Phi Pyramidal Square Labyrinth**: a single-file three.js rendering (`index.html`) of a 144′ × 144′ × 89′ public-park monument built on the golden ratio (144 : 89 ≈ Φ).
Live: https://sacred-geometry.github.io/square-labyrinth/ (GitHub Pages, `main`, root).

Sister site: [Sacred-Geometry/circular-labyrinth](https://github.com/Sacred-Geometry/circular-labyrinth) (89′ × 89′ × 34′), finished at v1.0 on 5 Dec 2026. Both use one page shell: the title block, the bottom dock, a side sheet with **Design** and **Plan & specs** tabs, and the same element ids, CSS and function names.

## The rebuild (ledger decision D6)

The square is rebuilt on the circular's finished page instead of porting features one at a time.

- **S5** copies circular-labyrinth's `index.html`, `statues/` and `tools/make-statues.mjs` and replaces only the square-specific parts: the golden layout constants, `buildMonument()`, the walking route, the views and the plan & specs.
- Everything else keeps the circular's ids, CSS and function names, so a fix in one site applies to the other: presets and saved designs, materials, water, torches, wind, plasma, planting, statues, your own images, sky, Rain and Walk the path.
- **S6 to S10** fit each feature group to the square: tiers instead of rings, the three diagonals instead of spokes, the open corner and the spire instead of the drum and dome.
- Until S5 merges, `index.html` is still v0.1 (935 lines, an older copy of the shell). Don't add features to v0.1.

## Square geometry (from v0.1)

- Footprint 144′ × 144′, spire apex 89′. The 89 mm study model scales by about Φ ft per mm (144 ÷ 89 in plan, 89 ÷ 55 in height).
- Four square rings. Three parallel diagonals (x + y = −11.5, 0.5 and 11.5 mm in the model) tie the southeast **open corner** to the center. Visitors enter through the east opening of the open corner and leave through the south opening.
- Colonnade tier tops 17′-10″ · 37′-3″ · 56′-8″ · 76′-1″ on the north and west sides; the south and east sides stay at parapet height (S6 adds a four-sided option). 36 columns, 19′-5″ bays. Lanes between rings 16′-2″ clear; diagonal lanes 9′-4″ to 10′-6″.
- Central spire: three stepped piers (SW, NW, NE), cross plates, apex 89′. Open-corner marker steps 3 · 5 · 8 · 13; Point B marker 5 · 8 · 13 · 21. The corner fountain runs down the open-corner marker into a pool.
- v0.1 has a 3′-3″ plinth with stairs and 1 : 12 ramps, and a 233′ square plaza.
- In v0.1 these live under `// ---------- geometry of the 89 mm skeleton ----------`. Carry them into the shell in feet.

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
