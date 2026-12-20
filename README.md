# Pague.lá brand system

The logo, the wordmark and the symbol of Pague.lá, a company of [actuar.group](https://actuar-group.github.io/brand-system/), with their usage rules and every file ready to download.

`index.html` is the brand system page (in Portuguese), live at https://paguela.github.io/brand-system/.

## The idea

One light, from cyan to purple. The whole brand is a single gradient: the light starts in cyan at the bottom left corner, goes through blue and violet and ends in purple. The logo is one piece: either all in the gradient, or all in white.

## Structure

```
.
├── index.html      Brand system page
├── logo/           Symbol and wordmark together
├── wordmark/       The name alone
└── symbol/         The symbol alone, the app icon and the favicon
```

### logo/ · symbol and wordmark

| File | Use |
|---|---|
| `paguela-logo-on-light` | In the gradient, on white and light backgrounds. **Default.** |
| `paguela-logo-on-dark` | All white, on the brand gradient and on dark backgrounds. |
| `paguela-logo-mono-night` | One color, night `#120040`. For one-color printing, stamps and engraving. |

SVG, PNG (transparent background) and PDF (outlined).

### wordmark/ · the name alone

| File | Use |
|---|---|
| `paguela-wordmark-on-light` | In the gradient. **Default.** |
| `paguela-wordmark-on-dark` | All white. |
| `paguela-wordmark-mono-night` | One color, night. |

SVG, PNG and PDF.

### symbol/ · the symbol alone

| File | Use |
|---|---|
| `paguela-symbol-gradient` | In the gradient, on light backgrounds. **Default.** |
| `paguela-symbol-on-dark` | White, on the gradient and on dark backgrounds. |
| `paguela-symbol-mono-night` | One color, night. |
| `paguela-app-icon` | White symbol on the gradient, with rounded corners. |
| `favicon.ico` | 16 to 64 px. |

SVG and PNG.

## Where the drawing comes from

The drawing is the vector published inline in the header of https://pague.la, kept as it is. The white version is the one in the group's logo bank and at https://actuar.group.

The gradient of the color version is the one in the group's logo bank: its geometry and its ten stops come from the first `radialGradient` in the site's inline logo. The site header paints the visible logo with a second, different gradient, which puts a cyan spot at the start of the name. This kit does not use that one.

The `mono-night` versions and the app icon are additions of this brand system, not official files.

## Colors

| Name | Hex | Use |
|---|---|---|
| Cyan | `#00F6FF` | Where the light starts |
| Blue | `#4378FF` | Between cyan and violet, buttons |
| Indigo | `#6A5CFF` | The middle of the path, the site's browser theme color |
| Violet | `#8E42FF` | The color that shows the most in the color logo |
| Purple | `#A900FF` | Where the gradient ends |
| Night | `#120040` | Dark background, one-color logo |
| Night purple | `#340082` | Where the night gets lighter |
| Highlight cyan | `#00CAFF` | Highlighted words on dark |

White text holds on the purple side of the gradient (5.08:1 on purple, 4.58:1 on indigo) and fails on the cyan side (1.34:1 on cyan). Cyan is text only on the night background.

## Gradients

```css
--brand-gradient-surface: radial-gradient(at 0% 100%, #00F7FF 0%, #4C97FF 22%, #7462FF 47%, #8E42FF 100%);
--brand-gradient-button:  linear-gradient(45deg, #22B5FF 0%, #4378FF 25%, #6A5CFF 50%, #8E42FF 75%, #A42CFF 100%);
--brand-gradient-night:   linear-gradient(180deg, #120040, #340082);
```

## Rules

- Symbol and name always have the same fill. Never paint each in a different color.
- On the brand gradient and on dark backgrounds, use the white version. The color logo disappears there.
- The light goes from cyan to purple, left to right. Never the other way round.
- The slant is part of the drawing. Do not slant it further, straighten it or stretch it.
- Keep a clear space around the logo equal to the height of the letter "a".
- Minimum size: 20 px tall on screen and 7 mm in print. Below that, use the symbol alone.
- In running text, write "Pague.lá": capital P, the dot and the accent.

## Typography

The site sets headings in its own typeface (`pague-la.woff`) and body text in Open Sans. The page uses Saira as a free substitute for headings.

## Download

The whole kit in one file: [paguela-brand-kit.zip](https://github.com/paguela/brand-system/releases/latest/download/paguela-brand-kit.zip). It is rebuilt on every change to `main`.

## Brand systems of the group

- actuar.group: https://actuar-group.github.io/brand-system/
- Actuar: https://actuar.github.io/brand-system/
- Toletus: https://toletus.github.io/brand-system/
- Ediz: https://edizeducation.github.io/brand-system/
- FácilFit: https://facilfit.github.io/brand-system/
