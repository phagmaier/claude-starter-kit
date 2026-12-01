# UI prototype

Show the user several genuinely different designs so they can react to real options ("I like C", "B's header with C's colors") instead of describing a design in words.

## Make the variants genuinely different

Default to three variants; never more than five. Variants must differ in structure and character, such as layout, information hierarchy, typography, color, and mood, not just color or copy. Three slightly different card grids is not a prototype. Use [frontend-design](../frontend-design/SKILL.md) to give each a distinct, intentional direction, and name each one (for example "B: Editorial").

## New project: standalone mockups

Build one self-contained HTML file, `docs/prototypes/<name>.html`, holding all variants.

- Show one or two representative screens per variant, filled with realistic content from the spec, so the user judges the real thing.
- A floating switcher bar at the bottom center shows the current variant's key and name, with arrows (and the ← → keys) to cycle. Store the current variant in the URL hash so a reload keeps it. Make the bar visually distinct from the designs.
- No build step or dependencies beyond fonts or CDN scripts.

When the user picks, iterate on the winner if asked, then reduce the file to the chosen design so it can serve as the visual reference linked from the spec.

## Existing app: variants of a page

Render the variants inside the real app, so they are judged against the real header, navigation, data, and density.

- Put the variants on the page's existing route (or inside the page that would host the new section), selected by a `?variant=` URL parameter. Keep the existing data loading; only the rendered part changes.
- Use a separate prototype route only when nothing existing could host the design. Follow the project's routing convention and put `prototype` in the path.
- Use the same floating switcher bar, updating the URL parameter so variants are shareable and survive reload. Don't capture arrow keys while an input is focused.
- Use the project's styling system. Variants may share small pieces such as a header, but not the layout.
- Keep variants read-only, or point mutations at stubs.
- Gate the variants and switcher to development so they never affect production.

Once a variant wins, implement it properly in the page, then remove the losing variants, the switcher, and any prototype route.
