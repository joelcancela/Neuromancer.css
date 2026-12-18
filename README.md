# Neuromancer CSS

A cyberpunk look for Bootstrap: black, turquoise and yellow, clipped corners, HUD panels and glitch buttons. Drop it in after Bootstrap 4.x or 5.x; no build step.

## Usage

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/joelcancela/Neuromancer.css@v2.0.5/neuromancer.css">
```

Load it after Bootstrap. Colors, glow, typography and spacing live in `--nmc-*` custom properties on `:root`, so they can be overridden.

## Fonts

Science Gothic (headings) and Chakra Petch (main text) are loaded from Google Fonts with an `@import` at the top of `neuromancer.css`. Display text keeps Science Gothic weight 375, 50% stretch and 0.033em letter spacing. Chakra Petch uses weight 400, 0.857rem size and 0.009em letter spacing by default; bold text uses weight 700, 0.854rem size and 0.001em letter spacing. No font file is stored in this repository. To avoid the request to Google, remove the `@import` and self-host both families under the same names.

## What is themed

- The Bootstrap components used by the projects: buttons, navbar, modals, forms, dropdowns, pagination, alerts and the Bootstrap 4 `.jumbotron`.
- Button variants in use are `.btn-info`, `.btn-light`, `.btn-danger` and `.btn-outline-secondary`. Buttons use a clipped lower-right corner; the outline uses an inset pseudo-element because `clip-path` clips ordinary borders and shadows.
- Reusable classes: `.nmc-panel`, `.nmc-card`, `.nmc-filter`, `.nmc-trigger`, `.nmc-effect`, `.nmc-chip`, `.nmc-box`, `.nmc-footer`, `.nmc-accent`, `.nmc-title-bar`, `.nmc-glow`, `.nmc-label`, `.nmc-text-outline` and `.nmc-link-caps`.
- Native `<label>` elements and `.nmc-label` share the theme's label typography and sizing; use `.nmc-label` on non-label elements.
- `prefers-reduced-motion` turns off the transitions and animations.

## License

[MIT](LICENSE). Science Gothic and Chakra Petch are distributed by Google Fonts under the SIL Open Font License 1.1 and keep their own terms.