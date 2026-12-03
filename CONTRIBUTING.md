# Contributing

## The source of truth

Figma is the design source; `tokens/` is the code source. Everything in `dist/`, `docs/tokens.md`,
`docs/components.md` and `preview/` is generated — never edit those by hand.

| Figma | Repo file |
|---|---|
| Primitives / Color | `tokens/primitives/color.json` |
| Primitives / Spacing & Radius, Sizing & Layout | `tokens/primitives/dimension.json` |
| Primitives / Font Family, Typography | `tokens/primitives/typography.json` |
| Primitives / Motion & Layers, Opacity | `tokens/primitives/motion.json` |
| Brand / Palette (DG, HBC) | `tokens/brand/dg.json`, `tokens/brand/hbc.json` |
| Semantic / Brand | `tokens/semantic/roles.json` |
| Semantic / Color (4 modes) | `tokens/themes/light.json`, `dark.json`, `hc-light.json`, `hc-dark.json` |
| Text styles | `tokens/styles/typography.json` |
| Effect styles | `tokens/styles/shadow.json` |
| Component sets | `components/components.json` |
| Iconography & Assets page | `icons/svg/<set>/<name>.svg` |

## Updating tokens after a Figma change

1. Change the variable or style in Figma.
2. Make the same change in the matching JSON file (format: [W3C Design Tokens](https://tr.designtokens.org/format/)).
   - Figma variable `a/b/c` → JSON path `a.b.c`.
   - An alias is written `"{path.to.token}"`, e.g. `"$value": "{brand.primary.700}"`.
   - A new semantic colour must be added to **all four** theme files; a new brand colour to **both** brand files
     (the build fails otherwise).
3. Run `npm run build` (Node 18+, no install needed). The build checks for missing modes, unknown or circular references,
   and name clashes.
4. Open `preview/index.html` through a local server (for example `npx serve .` and visit `/preview/`) to check it visually.
5. Commit `tokens/` **and** the regenerated `dist/`, `docs/` and `preview/`. CI fails if they are out of date.

## Adding or updating an icon

1. In Figma, select the icon component and export it as **SVG** (24×24 frame).
2. Save it as `icons/svg/<set>/<name>.svg` — `<set>` is `system`, `emoji`, `kyc` or `trade-report`; `<name>` is the
   kebab-case layer name without the `icon/` prefix (`icon/arrow-up` → `arrow-up.svg`).
3. For a single-colour icon, replace its colour with `currentColor` (`stroke="#111114"` → `stroke="currentColor"`) so it
   follows the text colour. Keep `viewBox="0 0 24 24"`. Give clip/gradient ids an icon-specific prefix so they can't
   clash when several icons are inlined on one page.
4. Run `npm run build`. It checks the name, the viewBox and duplicates, and regenerates the sprite, JS, JSON and docs.

## Versioning

[Semantic versioning](https://semver.org) on the token API:

- **patch** — value changes (a colour tweak).
- **minor** — new tokens or components.
- **major** — renamed or removed tokens (consumers' code breaks).

Bump `version` in `package.json`, add a `CHANGELOG.md` entry, rebuild, then tag: `git tag v2.1.0 && git push --tags`.
Consumers upgrade by changing the tag in their install URL.
