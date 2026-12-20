# Neuromancer CSS

A cyberpunk look for Bootstrap: black, turquoise and yellow, clipped corners, HUD panels and glitch buttons. Drop it in after Bootstrap 4.x or 5.x; no build step.

## Usage

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/joelcancela/Neuromancer.css@v2.0.6/neuromancer.css">
```

Load it after Bootstrap. Colors, glow, typography and spacing live in `--nmc-*` custom properties on `:root`, so they can be overridden.

## Fonts

Science Gothic (headings) and Chakra Petch (main text) are loaded from Google Fonts with an `@import` at the top of `neuromancer.css`. Display text keeps Science Gothic weight 375, 50% stretch and 0.033em letter spacing. Chakra Petch uses weight 400, 0.857rem size and 0.009em letter spacing by default; bold text uses weight 700, 0.854rem size and 0.001em letter spacing. No font file is stored in this repository. To avoid the request to Google, remove the `@import` and self-host both families under the same names.

## What is themed

The interactive showcase covers the themed Bootstrap navigation, buttons, dropdowns, modals, surfaces, forms, alerts, and pagination, plus the Neuromancer utilities and reduced-motion behavior.

![Neuromancer CSS theme preview](assets/neuromancer-preview.png)

Open the [showcase page](showcase.html) to view the sample in a browser.

## License

[MIT](LICENSE). Science Gothic and Chakra Petch are distributed by Google Fonts under the SIL Open Font License 1.1 and keep their own terms.