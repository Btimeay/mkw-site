# Design System: Wansan 完善

Updated 2026-12-24 to match the live homepage (`index.html`), combining calm wayfinding (**Civic Utility**) with tactile editorial craft.

## Color Palette
- **Paper background:** `#faf9f6`
- **Paper alt / section tint:** `#f1efe9`
- **Card surface:** `#ffffff`
- **Forest pine (primary brand):** `#1f332b` (deep footer/bar: `#172721`)
- **Terracotta (highlight / primary CTA):** `#c45c3e`
- **Warm amber (LED preview accent):** `#e9a23b`
- **Body ink:** `#1e211e`
- **Muted slate:** `#5a5e56`
- **Hairline rules:** `#d6d1c6`

## Typography
Loaded via Google Fonts (`fonts.googleapis.com`):
- **Display serif:** `DM Serif Display`
- **Body sans:** `Plus Jakarta Sans`
- **Technical / tabular mono:** `JetBrains Mono`
- **CJK brand mark (`完善`):** `Noto Serif TC`

## Core Patterns
- Crisp 1px hairline borders instead of heavy drop shadows or glassmorphism.
- Rounded pill buttons (`btn-pine`, `btn-terracotta`, `btn-ghost`) with subtle hover lift.
- Live interactive preview monitor (`#monitor`) inside a calm pine frame (working Countdown timer + HTML5 dot-matrix LED Scroller canvas).
- Documentary editorial photography framed with `FIG. 01` / `FIG. 02` captions.
- Subpages (`class-board/`, `lucky-draw/`, `guest-desk/`, `people-count/`, `obs/`) currently keep their own functional/tool-specific palettes and link back to the Wansan homepage.
