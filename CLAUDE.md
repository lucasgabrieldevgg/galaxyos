# GalaxyOS — design rules

Identity: solid Deep Space. Near-black blue `#05070F`, solid cyan
`#6EE7FF` as the single accent, one amber orbital dot `#F5B544` in the
logo (`logo.svg` / `prototype/logo.svg`). Display/clock type: Space
Grotesk (tabular numerals); text: Manrope.

Rules:
1. Solid surfaces only — no cyan-to-violet gradients, no gradient text,
   no glassmorphism (`backdrop-filter`). Wallpaper blobs stay faint.
2. TV first: focus ring + scale is the cursor. Entrance motion is a
   staggered rise on arrival; nothing moves under D-pad focus except
   the focus state itself. Respect `prefers-reduced-motion`.
3. The Roku channel (`roku/`) mirrors this identity but is a separate
   surface — visual commits to `prototype/` do not edit BrightScript.
4. UI is bilingual PT/EN; README stays pt-BR (local project), with
   screenshots from `docs/screenshots/`.
