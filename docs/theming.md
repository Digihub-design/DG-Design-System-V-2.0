# Theming: brands and modes

The system is white-label: one set of components serves two brands, each in four colour modes.
This mirrors the Figma variable collections exactly.

| Figma collection | Modes | In code |
|---|---|---|
| Primitives / Color, Spacing & Radius, Typography, … | one | `:root` custom properties, never change |
| Brand / Palette | DG, HBC | `data-brand="dg"` / `data-brand="hbc"` |
| Semantic / Brand | one (follows brand) | `primary.*`, `secondary.*`, `status.*` |
| Semantic / Color | Light, Dark, High Contrast Light, High Contrast Dark | `data-theme="light"` / `"dark"` / `"hc-light"` / `"hc-dark"` |
| Semantic / Icon Context | 10 | not exported: in code, icons use `currentColor` and inherit the text colour of their container |

## Brands

| | DG (DigiHub) | HBC |
|---|---|---|
| Primary (`brand.primary.*`) | blue | green |
| Secondary (`brand.secondary.*`) | navy | gold |
| Positive / success (`brand.positive.*`) | emerald | jade |
| Ink (`brand.ink`, used by `text.heading`) | navy 700 | green 950 |
| Text on secondary (`brand.on-secondary`) | white | neutral 950 |
| Product name (`brand.meta.product-name`) | DigiHub | HBC |

`brand.meta.*` (name, mark, product name, show-product-name) is available in JS/JSON for logo and title logic.

## Switching

```js
// brand: once at app start (white-label build or tenant config)
document.documentElement.dataset.brand = 'hbc';

// theme: from a user setting; remove the attribute to follow the OS
document.documentElement.dataset.theme = 'dark';
delete document.documentElement.dataset.theme;
```

Persist the user's theme choice and set the attribute before first paint (an inline script in `<head>`) to avoid a flash.

### Scoped themes

You can set `data-theme` / `data-brand` on any element to theme a section (for example a dark hero). For predictable
results put both attributes on `<html>`, and when you scope, scope one level deep.

## High contrast

`hc-light` and `hc-dark` raise text and border contrast (for example `border.default` goes from neutral 200 to neutral 600).
Offer them as an accessibility setting, or map them to the OS:

```js
const hc = matchMedia('(prefers-contrast: more)').matches;
const dark = matchMedia('(prefers-color-scheme: dark)').matches;
document.documentElement.dataset.theme = (hc ? 'hc-' : '') + (dark ? 'dark' : 'light');
```

## Rules that keep themes working

1. Style UI with **semantic** tokens only. Primitives and `brand.*` are for building the semantic layer and charts.
2. Pair foreground and background tokens from the same family: `text.on-brand` on `background.brand.default`,
   `text.on-error` on `background.error.solid`, `text.on-warning` on `background.warning.solid`.
3. Never use colour alone to carry meaning: gain/loss always gets ▲/▼ and a sign; status gets an icon or label.
4. Focus is always visible: `box-shadow: var(--dg-shadow-focus)` or `outline: 2px solid var(--dg-focus-ring-default)`.
5. Disabled: `background.disabled`, `text.disabled`, `border.disabled` (or `opacity.disabled` for whole controls).
