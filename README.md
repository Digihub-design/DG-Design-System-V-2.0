# DG Design System V-2.0

Design tokens, icons and component specs for **DigiHub (DG)** and **HBC** products, exported from the
[DG Design System V-2.0 Figma file](https://www.figma.com/design/pqDLH2c3ausHt17wdVWjWd/DG-Design-System-V-2.0).

One source of truth, ready for every stack:

| You use | Import | Docs |
|---|---|---|
| Plain CSS / any framework | `dist/css/dg-design-system.css` | [Getting started → CSS](docs/getting-started.md#css-custom-properties) |
| Tailwind CSS v3 | `dist/tailwind/preset.cjs` | [Tailwind v3](docs/getting-started.md#tailwind-css-v3) |
| Tailwind CSS v4 | `dist/tailwind/theme.css` | [Tailwind v4](docs/getting-started.md#tailwind-css-v4) |
| Sass | `dist/scss/_tokens.scss` | [Sass](docs/getting-started.md#sass) |
| JS / TypeScript / CSS-in-JS | `dist/js` (ESM + CJS + types) | [JavaScript](docs/getting-started.md#javascript--typescript) |
| React Native / Expo | `nativeTypography`, `getTheme()` | [React Native](docs/getting-started.md#react-native--expo) |
| Icons (SVG files, sprite, JS strings) | `icons/svg/`, `dist/icons/` | [Icons](docs/getting-started.md#icons) · [catalogue](docs/icons.md) |
| Anything else (Android, iOS, Style Dictionary) | `dist/json/*.json`, `tokens/*.json` (W3C DTCG) | [JSON](docs/getting-started.md#json) |

**Live token preview:** open [`preview/index.html`](preview/index.html) (switch brand and theme, click a swatch to copy its variable, search icons).

## Quick start

```bash
npm install github:Digihub-design/DG-Design-System-V-2.0#v2.1.0
```

```css
/* app.css */
@import "@digihub/dg-design-system/css";

.card {
  background: var(--dg-background-raised);
  color: var(--dg-text-primary);
  border: 1px solid var(--dg-border-default);
  border-radius: var(--dg-radius-lg);
  padding: var(--dg-spacing-16);
  box-shadow: var(--dg-shadow-sm);
}
.card:focus-visible { box-shadow: var(--dg-shadow-focus); }
```

```html
<!-- brand: dg | hbc   theme: light | dark | hc-light | hc-dark (omit to follow the OS) -->
<html data-brand="dg" data-theme="light">
  <h1 class="dg-text-heading-xl">Portfolio</h1>
</html>
```

Load the fonts the system uses: **Inter** (400, 500, 600, 700) and **JetBrains Mono** (400, for `code-sm`).

## What's inside

| | Count | Where |
|---|---|---|
| Brands | 2 — DG (blue / navy) and HBC (green / gold) | `tokens/brand/` |
| Themes | 4 — light, dark, high-contrast light, high-contrast dark | `tokens/themes/` |
| Semantic colours | 103 (text, background, border, icon, action, focus, data) + 12 brand roles | `tokens/themes/`, `tokens/semantic/` |
| Primitive colours | 114 across 12 ramps | `tokens/primitives/color.json` |
| Text styles | 28 | `tokens/styles/typography.json` |
| Shadows | 7 elevation + 4 focus rings | `tokens/styles/shadow.json` |
| Spacing, radius, sizing, breakpoints, motion, z-index, opacity | 70+ | `tokens/primitives/` |
| Icons | 208 SVGs, 24×24 — system (176), emoji (25), KYC (4), trade report (3) | `icons/svg/`, [docs/icons.md](docs/icons.md) |
| Component specs | 107 components with variants and accessibility rules | [docs/components.md](docs/components.md), `components/components.json` |

- **[Token reference](docs/tokens.md)** — every token, CSS variable and value in every brand and theme.
- **[Icons](docs/icons.md)** — every icon with its name; single-colour icons follow `currentColor`.
- **[Components](docs/components.md)** — every Figma component, its variants (→ props) and usage/accessibility rules.
- **[Theming](docs/theming.md)** — how brands and themes work and how to switch them.
- **[Contributing](CONTRIBUTING.md)** — how to update tokens when Figma changes.

## How tokens are layered

```
primitives  →  brand palette  →  brand roles  →  semantic (theme)  →  your UI
color.blue.700   brand.primary.700   primary.default   background.brand.default   .btn { background: var(--dg-background-brand-default) }
                 (DG = blue, HBC = green)            (light / dark / high contrast)
```

**Use semantic tokens in UI code** (`text.*`, `background.*`, `border.*`, `icon.*`, `action.*`, `focus.*`, `data.*`).
They switch automatically with brand and theme. Primitives (`color.blue.500`) never change, so a UI built on them
will not follow dark mode or the HBC brand.

## Naming

Token names match the Figma variable names, so designers and developers talk about the same thing:

| Figma variable | Token path | CSS variable | Tailwind class |
|---|---|---|---|
| `text/primary` | `text.primary` | `--dg-text-primary` | `text-text-primary` |
| `background/brand/default` | `background.brand.default` | `--dg-background-brand-default` | `bg-background-brand-default` |
| `border/default` | `border.default` | `--dg-border-default` | `border-border-default` |
| `spacing/16` | `spacing.16` | `--dg-spacing-16` | `p-4` (Tailwind's default scale already matches) |
| Text style `Heading/xl` | `typography.heading.xl` | class `.dg-text-heading-xl` | `text-heading-xl` |
| Effect style `Shadow/md` | `shadow.md` | `--dg-shadow-md` | `shadow-md` |

## Repository layout

```
tokens/          Source of truth (W3C Design Tokens / DTCG JSON). Edit these.
components/      components.json — component inventory and specs from Figma.
icons/svg/       Icon SVGs by set (system, emoji, kyc, trade-report). Edit or add these.
scripts/         build.mjs (zero-dependency build) and the preview template.
dist/            Generated outputs (CSS, SCSS, JS/TS, JSON, Tailwind, icon sprite). Do not edit.
docs/            Guides; tokens.md, components.md and icons.md are generated.
preview/         Generated token preview page.
```

Rebuild after changing `tokens/`, `components/` or `icons/svg/`:

```bash
npm run build   # Node 18+, no dependencies
```

## Status and known gaps

- **Brand logos are not exported yet** (Brand Logo DG / HBC components). Export them from Figma for now.
- Icon notes from Figma: `price-up-vol-down` and `logout-alt` have their artwork outside their component frame in Figma
  (exported here aligned to the artwork); `system-icons` is a check-in-circle glyph with a placeholder name; `copy` is
  rotated 90° in Figma; `map-pin` is a 20px component, centred in the 24px box here.
- **Components are specs, not code.** `docs/components.md` describes each component's variants and behaviour; there is no
  React/Vue component library in this repo yet.
- `accent.default` is a placeholder in Figma and should not be used.
- `spacing.10` and `spacing.14` are off the 4px grid and kept only for compatibility.
- Display text styles in Figma use +0.25% letter spacing, while the `letter-spacing/tight` variable is −0.25. The text
  styles are exported as they are in Figma.
- Figma's `icon/brand` colour is exported as `icon.brand.default` (a token can't also be a group).
- Breakpoints, durations and z-index values are marked "proposed defaults" in Figma.
- Deprecated Figma variables (`_deprecated/*`) are not exported.

## License

[MIT](LICENSE)
