# Getting started

## Install

The package is installed straight from GitHub (no npm registry needed). Pin a tag so builds are reproducible:

```bash
npm install github:Digihub-design/DG-Design-System-V-2.0#v2.1.0
# or: pnpm add github:Digihub-design/DG-Design-System-V-2.0#v2.1.0
# or: yarn add @digihub/dg-design-system@github:Digihub-design/DG-Design-System-V-2.0#v2.1.0
```

The package name is `@digihub/dg-design-system`. Not using npm? Copy the files you need from `dist/`.

### Fonts

The tokens expect **Inter** (400, 500, 600, 700) and **JetBrains Mono** (400). For example:

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono&display=swap">
```

Or self-host with `@fontsource/inter` and `@fontsource/jetbrains-mono`.

---

## CSS custom properties

```css
@import "@digihub/dg-design-system/css";            /* tokens + text-style classes */
/* or pick: */
@import "@digihub/dg-design-system/css/tokens.css";      /* custom properties only */
@import "@digihub/dg-design-system/css/typography.css";  /* .dg-text-* classes only */
```

Set the brand and theme on `<html>`:

```html
<html data-brand="dg" data-theme="light">
```

| Attribute | Values | Default |
|---|---|---|
| `data-brand` | `dg`, `hbc` | `dg` |
| `data-theme` | `light`, `dark`, `hc-light`, `hc-dark` | follows the OS (`prefers-color-scheme`) |

Every token is a CSS variable named `--dg-<token path with dashes>`:

```css
.button-primary {
  background: var(--dg-action-primary-default);
  color: var(--dg-text-on-brand);
  border-radius: var(--dg-radius-md);
  padding: var(--dg-spacing-8) var(--dg-spacing-16);
  transition: background var(--dg-duration-150) var(--dg-easing-standard);
}
.button-primary:hover   { background: var(--dg-action-primary-hover); }
.button-primary:active  { background: var(--dg-action-primary-pressed); }
.button-primary:focus-visible { outline: none; box-shadow: var(--dg-shadow-focus); }
.button-primary:disabled { background: var(--dg-background-disabled); color: var(--dg-text-disabled); }
```

Text styles are classes: `.dg-text-heading-xl`, `.dg-text-body-md`, `.dg-text-data-sm` … (full list in
[tokens.md](tokens.md#typography)). `data-*`, `code-sm` include `font-variant-numeric: tabular-nums`.

## Tailwind CSS v3

```js
// tailwind.config.js
module.exports = {
  presets: [require('@digihub/dg-design-system/tailwind')],
  content: ['./src/**/*.{html,js,jsx,ts,tsx,vue}'],
};
```

```css
/* your main CSS */
@import "@digihub/dg-design-system/css/tokens.css";
@tailwind base; @tailwind components; @tailwind utilities;
```

```html
<div class="bg-background-raised text-text-primary border border-border-default rounded-lg p-4 shadow-sm">
  <h2 class="text-heading-md text-text-heading">Holdings</h2>
  <p class="text-data-sm text-data-gain">▲ +2.45%</p>
  <button class="bg-action-primary-default hover:bg-action-primary-hover text-text-on-brand rounded-md px-4 py-2 text-button-label focus-visible:shadow-focus">Buy</button>
</div>
```

What the preset adds (all under `theme.extend`):

| Tailwind key | From | Example class |
|---|---|---|
| `colors` | semantic tokens (as `var(--dg-*)`) + primitive ramps (hex) | `bg-background-subtle`, `text-text-secondary`, `border-border-input`, `bg-blue-500` |
| `fontSize` | 28 text styles (size, line height, weight, letter spacing) | `text-heading-lg`, `text-body-sm`, `text-label-overline` |
| `fontFamily` | Inter / JetBrains Mono | `font-sans`, `font-mono` |
| `borderRadius` | radius tokens | `rounded-sm` (4px), `rounded-md` (6px), `rounded-lg` (8px), `rounded-xl` (12px), `rounded-full` |
| `boxShadow` | shadows + focus rings | `shadow-md`, `shadow-focus`, `shadow-focus-error` |
| `zIndex`, `transitionDuration`, `transitionTimingFunction`, `opacity`, `screens` | motion and layer tokens | `z-modal`, `duration-200`, `ease-standard`, `opacity-disabled` |

**Spacing:** the system's 4px grid already equals Tailwind's default scale, so use the normal classes:

| Token | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 20 | 24 | 32 | 36 | 40 | 48 | 64 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Tailwind | `0.5` | `1` | `1.5` | `2` | `2.5` | `3` | `3.5` | `4` | `5` | `6` | `8` | `9` | `10` | `12` | `16` |

> Semantic colours are CSS variables, so Tailwind's opacity modifier (`bg-text-primary/50`) does not work on them.
> Primitive colours are plain hex and do support it.

## Tailwind CSS v4

```css
@import "tailwindcss";
@import "@digihub/dg-design-system/css/tokens.css";
@import "@digihub/dg-design-system/tailwind/theme.css";
```

Class names are the same as with v3 (`bg-background-raised`, `text-heading-lg`, `shadow-focus`, `rounded-lg`). Note the
theme file replaces Tailwind's built-in `blue`, `red`, `green`, `neutral`, … ramps with the DG ones.

## Sass

```scss
@use "@digihub/dg-design-system/scss" as dg;

.panel {
  background: dg.$dg-background-raised;   // = var(--dg-background-raised)
  @include dg.dg-text-title-md;
}
```

The Sass variables point at the CSS variables, so load `tokens.css` too.

## JavaScript / TypeScript

```ts
import { getTheme, primitives, typography, cssVars, themes, brands } from '@digihub/dg-design-system';

const t = getTheme('hbc', 'dark');      // resolved hex values for one brand + theme
t.background.brand.default;             // '#008131'
t.shadow.focus;                          // '0px 0px 0px 4px #00561e'
primitives.spacing['16'];                // '16px'
typography.heading.xl;                   // { fontFamily, fontSize: '30px', fontWeight: 600, lineHeight: '38px', ... }
cssVars.text.primary;                    // 'var(--dg-text-primary)'  → best for CSS-in-JS: follows theme switching
```

Fully typed (`dist/js/index.d.ts`). Works with `import` and `require`.

**CSS-in-JS (styled-components, Emotion, vanilla-extract …):** prefer `cssVars` plus `tokens.css`, so brand/theme
switching stays a single attribute change. Use `getTheme()` only where you need real values (charts, canvas, emails).

## React Native / Expo

React Native has no CSS variables, so use resolved values:

```tsx
import { getTheme, nativeTypography } from '@digihub/dg-design-system';
import { useColorScheme, Text, View } from 'react-native';

export function Holding() {
  const t = getTheme('dg', useColorScheme() === 'dark' ? 'dark' : 'light');
  return (
    <View style={{ backgroundColor: t.background.raised, borderColor: t.border.default, borderWidth: 1, borderRadius: 8, padding: 16 }}>
      <Text style={{ ...nativeTypography.title.md, color: t.text.heading }}>NABIL</Text>
      <Text style={{ ...nativeTypography.data.sm, color: t.data.gain }}>▲ +2.45%</Text>
    </View>
  );
}
```

`nativeTypography` uses unitless numbers, `fontWeight` as a string and `fontVariant: ['tabular-nums']` where needed.
Font family names assume the fonts are registered as `Inter` / `JetBrains Mono`; with `expo-font` and per-weight files
map `fontWeight` to the matching family (e.g. `Inter_600SemiBold`).

## Icons

208 icons, 24×24, browsable in [icons.md](icons.md) and the preview page. Single-colour icons are drawn with
`currentColor`, so set `color` on the icon (or its parent) to a semantic icon token. Three trade-report icons are
multicolour and keep their own colours.

| You want | Use |
|---|---|
| One SVG file per icon (React with SVGR, Vite, Angular, plain `<img>`) | `icons/svg/<set>/<name>.svg` |
| A sprite, one HTTP request | `dist/icons/sprite.svg` → `<use href="sprite.svg#dg-icon-<name>">` |
| SVG strings in JS (Vue `v-html`, Svelte `{@html}`, web components) | `import { icons } from '@digihub/dg-design-system/icons'` |
| React Native | `icons/svg/*` with `react-native-svg-transformer`, or `SvgXml` from `react-native-svg` with `icons[name]` |

Sets: `system` (176), `emoji` (25), `kyc` (4), `trade-report` (3). Names are kebab-case and unique across sets.

**Sprite (any framework):**

```html
<!-- inline the sprite once per page (or reference it from your public folder) -->
<svg class="icon" width="20" height="20" aria-hidden="true"><use href="/sprite.svg#dg-icon-search"/></svg>
```

```css
.icon { color: var(--dg-icon-secondary); flex: none; }
button:hover .icon { color: var(--dg-icon-primary); }
```

**React (Vite + `vite-plugin-svgr`, or Next.js with `@svgr/webpack`):**

```tsx
import SearchIcon from '@digihub/dg-design-system/icons/svg/system/search.svg?react';

<button aria-label="Search"><SearchIcon width={20} height={20} aria-hidden /></button>
```

**Typed icon component from the strings:**

```tsx
import { icons, type IconName } from '@digihub/dg-design-system/icons';

export function Icon({ name, size = 24, label }: { name: IconName; size?: number; label?: string }) {
  return (
    <span role={label ? 'img' : undefined} aria-label={label} aria-hidden={label ? undefined : true}
      style={{ display: 'inline-flex', width: size, height: size }}
      dangerouslySetInnerHTML={{ __html: icons[name].replace('width="24" height="24"', 'width="100%" height="100%"') }} />
  );
}
```

`IconName` is a union of every icon name, so typos fail type-checking. The strings come from this repo, not user
input, so injecting them is safe.

**Accessibility:** decorative icons get `aria-hidden="true"`; an icon-only button needs an `aria-label` (and a Tooltip,
per the Icon Button spec). Don't rely on an icon alone to show status.

## JSON

| File | Shape | Use for |
|---|---|---|
| `tokens/**/*.json` | W3C Design Tokens (DTCG) with aliases | Style Dictionary, Tokens Studio, other generators |
| `dist/json/tokens.resolved.json` | Same structure as the JS exports | Native apps, scripts |
| `dist/json/tokens.flat.json` | `{ "dg/light": { "text.primary": "#111114", … }, … }` | Android/iOS generators, lookups |
