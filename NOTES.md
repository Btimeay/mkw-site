# NOTES - MKW shop site

Brief: `studio/briefs/mkw-site.md` (GO by MK 2026-12-12).

## What is in the folder
- `index.html` - whole site, CSS and JS inline. Shop links are in one `LINKS` block at the top of the file.
- `img/` - `countdown-fullscreen.png` (Open Graph preview), `icon-512.png` (Countdown icon, apple-touch-icon), `icon.png`, `favicon.png` (copy of icon.png, 256x256).
- `fonts/` - Barlow 500/700/800 and Barlow Condensed 700 (latin + latin-ext woff2, SIL OFL, `BARLOW-LICENSE.txt`) for the shop page; Inter Bold is kept for the OBS maker. No Google Fonts, no third-party requests.

## Redesign 2026-12-14 (approved by MK)
- Shop page rebuilt in the "Departure board" look (Impeccable design skill): yellow station-sign fields, a black split-flap departures board with one row per app, Download Free and Buy Pro side by side in each row. Design record: `DESIGN.md`; product facts: `PRODUCT.md`; direction: `.impeccable/surfaces/index-html.md`.
- Facts, prices, versions and all four shop links unchanged. Nav "FAQ" (was "Questions"). Board ticket reads "~72 MB" / "Windows 10/11".
- Countdown board shows real values at load, then flips each second; label cycles Service / Doors / Exam every 7 s. Reduced motion: static. Pauses when the tab is hidden.
- Tested: phone 320/390 and desktop 1440 (no sideways scroll, first Download Free visible without scrolling), scripts pass `node --check`, Impeccable finish review: ship.
- The OBS maker (`obs/`) still has the old look; to be moved to this look later.

## What was tested (by Dev)
- [x] Inline scripts extracted and checked with `node --check` - passes.
- [x] Only external URLs in the file are the four shop links from the brief, the two GitHub releases pages (Latest version links), og:image/og:url (plus a placeholder in an HTML comment).
- [x] No trackers, cookies, external scripts or fonts.
- [ ] Browser testing - not done by Dev; see checklist below.

## Browser checklist (for the tester)
1. Open `index.html` straight from disk (double-click). No console errors.
2. Click all four shop buttons: LED Download Free -> github.com/Btimeay/led-scroller/releases/latest; LED Buy Pro -> weemeng.gumroad.com/l/zbwbkl; Countdown Download Free -> github.com/Btimeay/mkw-countdown/releases/latest; Countdown Buy Pro -> weemeng.gumroad.com/l/teuff. Each opens in a new tab.
3. Nav links (MKW Countdown, LED Scroller, FAQ) jump to the right section.
4. LED ticker scrolls along the bottom of the fake slide, loops, and is readable.
5. Countdown starts at 04:59, counts down each second, loops back to 04:59 after 00:00.
6. Turn on reduced motion (Windows: Settings > Accessibility > Visual effects > Animation effects Off; or DevTools > Rendering > prefers-reduced-motion: reduce). Ticker stops (text shown static); countdown stops at 04:59. Toggling back restarts both without reload.
7. 375px wide (DevTools device mode): no sideways scroll, buttons full width, tables readable, ticker text fits the strip.
8. 1440px wide: layout centred, two-column product details.
9. Favicon shows in the tab. Headings use Inter Bold (check DevTools > Computed > Rendered fonts).
10. FAQ items open and close by click and keyboard (Tab + Enter).
11. Year in the footer shows the current year.

## Changes 2026-12-12 (approved by MK)
- Download help (small text) under each Download Free button: which .exe to pick under Assets, about 72 MB, Windows 10 or 11, plus the "More info, then Run anyway" step. FAQ entry kept.
- "floats over your slides" changed to "floats over PowerPoint" (only PowerPoint is tested).
- Offline wording now "Works offline. Pro needs internet once to activate." (LED list and FAQ).
- LED Scroller: added the church nursery line (check-in code, not the child's name; for churches running PowerPoint).
- MKW Countdown section now comes before LED Scroller; hero red button is "See MKW Countdown", ghost is "See LED Scroller"; nav reordered to match.
- "Latest: v1.0.2" (Countdown) and "Latest: v2.1" (LED Scroller) under the buttons, linking to each GitHub releases page.
- Inline scripts re-checked with node --check; grep confirms no "over your slides" and no "activated once".

## Known limits
- Contact email is a placeholder ("email coming soon") with a `TODO MK` comment.
- LED Scroller has no app icon on the site (none was given in the brief); only the Countdown icon is shown.
- Live countdown element used for the demo; the real screenshot is used only as the Open Graph preview image.
- The "Unknown publisher" FAQ says the apps are not signed with a paid code-signing certificate - MK to confirm this is accurate.
- Refund wording follows the brief; no local copy of the Gumroad page text was found to compare word for word.

## Ideas (not built)
- Show the real Countdown screenshot under the live demo.
- Add an LED Scroller icon next to its heading once one exists.
