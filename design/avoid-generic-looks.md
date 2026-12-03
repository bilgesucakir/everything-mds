---
domain: design, web, ios
part: checklists
summary: Choosing colours and fonts on purpose, and avoiding looks that read as template or AI-generated
adapt: The list of looks to avoid is a matter of taste and changes with fashion; edit it for the project.
---

# A design that looks chosen, not generated

Write the decisions in a `DESIGN.md` before building screens.

## Looks to avoid unless there is a stated reason

- Violet or gradient-heavy themes, and gradient washes as decoration.
- Near-black backgrounds with one neon accent.
- Cream backgrounds with a terracotta accent and a high-contrast serif.
- The same rounded card with the same soft shadow for everything.
- Pill badges on every attribute, and a different colour for every category.
- Small all-capital labels above headings.
- Whatever fonts are currently the default pick of design generators: choose a font for a reason you can write down.

## What to do instead

- [ ] One brand colour, used for actions and links; neutral greys for the rest.
- [ ] Take the colour or type from the product's subject, place or audience, and say which.
- [ ] Plain lists and tables where the content is a list or a table.
- [ ] Compare two or three options on a real screen with realistic (fictional) content before choosing.

## Checks for any choice

- [ ] Contrast: 4.5:1 for text, 3:1 for large text, control borders and focus rings, in light and dark.
- [ ] Colour is never the only way to show information.
- [ ] The font has every character of every shipped language; set the page language so capital letters follow its rules.
- [ ] Licence checked and font files self-hosted (see [`fonts.md`](fonts.md)).
- [ ] Large text settings do not break the layout.

## DESIGN.md outline

1. Who uses it and what they come to do.
2. Colours with hex values for light and dark, and what each is used for.
3. Fonts, weights, sizes and where the licence files are.
4. Spacing, corner radius, and the few components that repeat.
5. Looks deliberately left out.
