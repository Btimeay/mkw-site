# Notes — Wansan 完善 Shop Site (`mkw-site`)

## 2026-12-24 — Homepage Redesign & Repairs
- Merged PR #1 (`redesign-wansan` → `main`, commit `2144318`): replaced the legacy yellow/black Departure Board homepage with the warm-white (`#faf9f6`), forest-pine (`#1f332b`), and terracotta (`#c45c3e`) **Wansan 完善** editorial redesign.
- Added documentary stage and front-desk photography: `img/hall-stage.jpg`, `img/front-desk.jpg`.
- Updated GitHub repository description to `Wansan shop site: LED Scroller and Wansan Countdown` (kept repo name `mkw-site`).
- Six subpage repair commits shipped to `main`: Guest Desk table/chairs & iPad rotation delay (`2b029e1`, `3df2902`), OBS ticker repair (`e583664`), Lucky Draw repair (`db07123`), Class Board repair (`604980d`), People Count repair (`821de53`).
- Fixed `#apps` back links and added `完善` to the `obs/index.html` header (`7b41b69`).
- Added favicon (`img/favicon.png`), meta description, and Open Graph tags (`og:image` → `img/hall-stage.jpg`) to `index.html` (`5471404`).
- Updated root docs (`README.md`, `DESIGN.md`, `PRODUCT.md`, `NOTES.md`) to match the live Wansan site and 3-PC licence.

## Known Notes / Future Optional Cleanup
- All 5 free-tool subpages currently use zero visible `MKW` branding, but each still keeps its own visual theme rather than matching the homepage's exact editorial palette.
- Homepage loads `DM Serif Display`, `Plus Jakarta Sans`, `JetBrains Mono`, and `Noto Serif TC` from Google Fonts (`fonts.googleapis.com`).
- Legacy images `img/countdown-fullscreen.png`, `img/icon-512.png`, and `img/icon.png` are unused on the homepage (kept intact until explicitly deleted).
