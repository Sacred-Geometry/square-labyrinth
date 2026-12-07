# Handoff · square-labyrinth

Updated 7 Dec 2026, end of S24.

## State
`index.html` is the circular's v1.0 shell with the square: parapets, three diagonals, colonnade tiers, styled marks, spire (or none), canopy and spire program, water and fire, wind, plasma, planting, statues, floor inlays, your own image, plaque and banner pictures. Seven views and Walk the path, both sheet tabs, eleven named presets plus My presets, Copy/Paste JSON, Export PNG.

## This session (S24)
- **Dock:** only the views (Aerial · Elevation · Eye level · Approach · Entrance · Center · Plan · Rain · Walk the path) and the sun (time, season). People, Labels, Plaza trees, Soft shadows and Colonnade infill moved into the sheet.
- **Design tab:** nine `<details class="sec">` sections (Presets and saving open by default, Form, Canopy and spire, Marks and fountain, Style, Art and images, Elements, Site and sun, Show), open state kept in `localStorage` (`phiSquare1.sections`), Expand all / Collapse all, a one-line state on each closed section. Show holds every plain tick box in labelled groups. Copy design notes moved up to Presets.
- **Clarity edit:** labels cut to four words or fewer; every note is a short line plus an ⓘ button (`button.info`, `aria-expanded`, Esc or a second click closes) that opens the full tightened text (`p.more`). Dynamic notes keep their ids and update inside it; the button turns red when the text holds a warning. Plan & specs: About, the golden ratio and Credits sit behind More.
- Every element id kept. Checked: JSON round trip over all eleven presets, no console errors, nothing wider than the sheet at 375 px, Design tab closed fits 1280×720 and 375×667. Section list and ⓘ component names are in `AGENTS.md` for the circular port.

## Known problems
- The spire hiding the inlay and the small kinetic rotors apply only with the spire on; Spire: None shows the inlay whole and the center piece at full size.
- With the oculus off, a spire thicker than the walls pokes through the closed apex. At 21′ and 34′ the eave is under 8′, so the portals can't give 8′. The Entrance view stands inside the portal with canvas to the ground.
- At 21′ the cascade pool is 1′ and 0.8′ from the route; the corner figure needs 89′ or more (a 2½′ figure). The statue plinth overhangs its 13′ block by about 2″.
- The new marks' lips and veneer are not drawn in the plan view; Golden canvas pyramid hides the cascade from the aerial view.
- Carried over: small sides (ramp past the plaza, the channel meets landings, human-scale pieces look large, the plinth drops the low tiers); diagonals off 45° away from 1 : 5; Approach above eye level; no canopy sun shadow; plan view lacks the plaque.

## Next
S25 faster first load and faster settings (Opus · high). S17 (README and SEO) and S18 release are still open.
