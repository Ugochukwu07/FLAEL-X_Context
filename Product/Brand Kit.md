---
type: product
status: living
updated: 2026-12-25
---

# Brand kit

The look and voice of FLAEL X. Source files are in `Context/FLAEL X brand kit/` (added 2026-12-25): `FLAEL X brand guidelines.pdf`, `Read me first.txt`, and the folders `logo/`, `print/`, `social/`. This note is the working summary. If it disagrees with the PDF, the PDF wins and this note gets fixed. Product scope: [[PRD V1]]. Rule for new work: [[Decision Log]].

**Status:** the kit is the brand. The storefront already follows it ([[Frontend]]). The dashboard does not yet ([[Dashboard]]).

## Idea

Tagline: **Closer, on your terms.** Confident, private and welcoming. Intimate wellness, personal care and education for adults aged 18 and above. The mark is the "Two Curves" logo, Direction A in [[PRD V1]]: two mirrored curves make the X, close without crossing, and the gap stays open at every size.

## Colour

| Name | Hex | Use |
|---|---|---|
| Aubergine | `#2A1126` | Main colour for backgrounds and text |
| Shell | `#F6F1F0` | Main light background |
| Rose | `#E0A99C` | The X on dark, warm panels |
| Claret | `#8A1F3F` | The X on light, buttons |

Pairs the kit says read clearly: Shell on Aubergine, Rose on Aubergine, Aubergine on Shell, Claret on Shell, Aubergine on Rose. Use only these pairs for text. CMYK values (Aubergine 75 90 50 65, Shell 3 5 4 0, Rose 10 38 34 0, Claret 28 98 62 26) are a starting point. Print colours are RGB in the files, so approve a printed proof.

The storefront adds shades of these (for example `aubergine-deep`, `rose-soft`, `claret-bright` in `flael-x/src/app/globals.css`). Those shades were chosen while building, not by the kit. Keep new ones close to the four above.

## Type

- **Tenor Sans** for headings. Sentence case, 24 px or larger, never bold.
- **Jost** for everything else. Regular for reading, Medium for labels and buttons.
- Both are free on Google Fonts, including for commercial use. The storefront loads them with `next/font/google` in `flael-x/src/app/layout.tsx`.

## Logo

Files in `logo/`: on-light, on-dark, black, white, stacked (light and dark), app icon, and the symbol in black, white, claret, rose and small-size. SVG and PDF are vector; PNG is for everyday use.

- Colour logo on light: aubergine word, claret X. On dark: shell word, rose X. One-colour black and white exist for single-colour jobs.
- Clear space: half the letter height on every side.
- Smallest sizes: logo 96 px or 25 mm wide; symbol 16 px or 5 mm.
- Below 32 px use `symbol-small-size` (wider gap). From 32 px up use the standard symbol.
- Do not: stretch, close the gap in the X, change the colours, tilt, put it over a pattern, or set the symbol beside the logo.
- Always start from a supplied file. Never redraw it.

## Pattern

The symbol repeated edge to edge, only slightly lighter or darker than its background. For the inside of boxes and tissue paper. **Never on the outside of a delivery**, which matches PRD US-06 (no logo or product names on packaging).

## Voice

Write as a knowledgeable friend would: plain, warm, never winking. Name things properly, skip innuendo, and never mention products where others may see.

| We say | We avoid |
|---|---|
| Intimate wellness | Adult toys, naughty extras |
| Your order is on its way | Your massager has shipped |
| Ask us anything | Don't be shy |
| Many people feel this | This is perfectly normal, relax |
| For adults aged 18 and above | XXX, 18+ only |

This applies to emails, SMS, WhatsApp, notifications, order statuses and anything shown on a lock screen, as well as the site. Product names must never appear in a message that others could see.

## Print and social

- `print/`: business card (90 x 55 mm), thank-you card (A6), seal sticker (50 mm circle, die cut), tissue paper (500 x 700 mm). PDFs with 3 mm bleed, no crop marks.
- `social/`: ready PNGs: page cover, profile picture, and posts and a story for education, privacy, product and questions.
- Pieces that carry your own details (business card back, letterhead, envelope, label, thank-you card back, email signature) are on the design canvas with blanks in square brackets. That canvas is not in this folder.

## Where it is used in the code

- `flael-x/`: palette, fonts and `themeColor: #2a1126` follow the kit. `flael-x/public/brand/` holds the app icon and the 192 and 512 px PWA icons.
- `Dashboard/`: follows the kit since 2026-12-25. Palette and fonts are in `Dashboard/src/styles.css` (Tenor Sans for h1 and large figures, Jost for the rest). The logo is the supplied SVGs in `Dashboard/src/assets/brand/` (`Logo` and `StackedLogo` in `src/components/Logo.tsx`), and `public/favicon.svg` is the supplied app icon. The old draw-in animation of the redrawn curves is gone, because the official symbol is a filled shape.

## Gaps

- The kit has no colours for success, warning or error. The dashboard needs them (stock levels, order states), so it uses its own muted set, **chosen while building, not by the kit**: success `#2F6B4F` on `#E3EFE8`, warning `#8A5A12` on `#F6E9D0`, danger `#B3261E` on `#F8DFDC`. Danger is kept clearly away from claret, which is the primary button colour. Confirm with the designer ([[Open Questions]]).
- No guidance for dense admin screens (tables, forms). The kit is written for customers.
