# Changelog

## 2.1.0 — 2026-12-03

- Added 208 icons from Figma *Iconography & Assets*: system (176), emoji (25), KYC (4), trade report (3), as 24×24 SVGs
  in `icons/svg/`. Single-colour icons use `currentColor`.
- New outputs: `dist/icons/sprite.svg` (`#dg-icon-<name>`), `dist/icons/index.{mjs,cjs,d.ts}` (SVG strings + `IconName`
  type), `dist/icons/icons.json`. Package exports `./icons`, `./icons/sprite.svg`, `./icons/svg/*`.
- Docs: `docs/icons.md` catalogue, icon usage in getting started, icon grid with search in the preview page.

## 2.0.0 — 2026-12-03

First code release of DG Design System V-2.0, exported from the Figma file.

- Tokens in W3C DTCG format: 114 primitive colours, 2 brand palettes (DG, HBC), 12 brand roles, 103 semantic colours
  in 4 themes (light, dark, high-contrast light, high-contrast dark), 28 text styles, 11 shadows, spacing, radius,
  sizing, breakpoints, motion, z-index and opacity.
- Outputs: CSS custom properties with `data-brand` / `data-theme` switching, typography classes, Sass, ESM/CJS with
  TypeScript types, React Native typography, resolved and flat JSON, Tailwind v3 preset and Tailwind v4 theme.
- Docs: token reference, component inventory (107 components with variants and accessibility notes), theming guide,
  live preview page.
