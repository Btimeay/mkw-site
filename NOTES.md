# NOTES - MKW shop site

Brief: `studio/briefs/mkw-site.md` (GO by MK 2026-12-12).

## What is in the folder
- `index.html` - whole site, CSS and JS inline. Shop links are in one `LINKS` block at the top of the file.
- `img/` - `countdown-fullscreen.png` (Open Graph preview), `icon-512.png` (Countdown icon, apple-touch-icon), `icon.png`, `favicon.png` (copy of icon.png, 256x256).
- `fonts/` - Inter Bold (latin) woff2 plus its licence. Used for headings and buttons only. Body text uses Inter if installed, else the system font. No Google Fonts, no third-party requests.

## What was tested (by Dev)
- [x] Inline scripts extracted and checked with `node --check` - passes.
- [x] Only external URLs in the file are the four shop links from the brief (plus a placeholder in an HTML comment).
- [x] No trackers, cookies, external scripts or fonts.
- [ ] Browser testing - not done by Dev; see checklist below.

## Browser checklist (for the tester)
1. Open `index.html` straight from disk (double-click). No console errors.
2. Click all four shop buttons: LED Download Free -> github.com/Btimeay/led-scroller/releases/latest; LED Buy Pro -> weemeng.gumroad.com/l/zbwbkl; Countdown Download Free -> github.com/Btimeay/mkw-countdown/releases/latest; Countdown Buy Pro -> weemeng.gumroad.com/l/teuff. Each opens in a new tab.
3. Nav links (LED Scroller, MKW Countdown, FAQ) jump to the right section.
4. LED ticker scrolls along the bottom of the fake slide, loops, and is readable.
5. Countdown starts at 04:59, counts down each second, loops back to 04:59 after 00:00.
6. Turn on reduced motion (Windows: Settings > Accessibility > Visual effects > Animation effects Off; or DevTools > Rendering > prefers-reduced-motion: reduce). Ticker stops (text shown static); countdown stops at 04:59. Toggling back restarts both without reload.
7. 375px wide (DevTools device mode): no sideways scroll, buttons full width, tables readable, ticker text fits the strip.
8. 1440px wide: layout centred, two-column product details.
9. Favicon shows in the tab. Headings use Inter Bold (check DevTools > Computed > Rendered fonts).
10. FAQ items open and close by click and keyboard (Tab + Enter).
11. Year in the footer shows the current year.

## Known limits
- Shop buttons get their URLs from JavaScript (so links live in one place). With JS turned off they point to `#`.
- `og:image` is a relative path. Most link previewers (Facebook, WhatsApp, etc.) need a full URL - change it after hosting.
- Contact email is a placeholder ("email coming soon") with a `TODO MK` comment.
- LED Scroller has no app icon on the site (none was given in the brief); only the Countdown icon is shown.
- Live countdown element used for the demo; the real screenshot is used only as the Open Graph preview image.
- The "Unknown publisher" FAQ says the apps are not signed with a paid code-signing certificate - MK to confirm this is accurate.
- Refund wording follows the brief; no local copy of the Gumroad page text was found to compare word for word.

## Ideas (not built)
- Show the real Countdown screenshot under the live demo.
- Add an LED Scroller icon next to its heading once one exists.
- Add `noscript` fallback links if MK wants links to work with JS off.
