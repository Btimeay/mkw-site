# NOTES - LED Scroller for OBS (free overlay)

Brief: `studio/briefs/obs-overlay.md` (GO by MK 2026-12-12, backlog #7).

## What is in the folder
- `index.html` - the maker page: controls, live preview, "Download overlay", OBS steps, LED Scroller promo. All CSS/JS inline. Uses `../fonts/` Inter for headings.
- The overlay file `mkw-ticker.html` is made in the browser (no server). `buildOverlay()` joins a small HTML shell, the `mkwTicker()` engine (copied from the page with `toString()`), and the settings as JSON with the logo as a data URL. The preview iframe runs the exact same string, so preview = download.
- Engine: LED Scroller's dot renderer (text bitmap at `rows` high -> lit dots, round dots, glow, unlit dots on the black board, logo next to text, logo "original" or "same as text"), plus its logo white-background removal and trim. Scroll is time-based (rAF + delta, capped at 60 ms).

## Controls
Messages (one per line, max 1200 characters), logo (optional), logo colour (original / same as text), between messages (logo / gap), LED colour (red, amber, green, blue, white), dot size (small / medium / large = 30 / 22 / 16 rows), speed 1-15, direction, background (see-through / black LED board), strip height (80 / 120 / 160 / 200, used for the OBS steps and preview shape). Settings are saved in localStorage.

## What was tested (by Dev)
- [x] `node --check` on the maker page script - passes.
- [x] `node --check` on the script inside a generated `mkw-ticker.html` - passes.
- [x] Node test: message `Hi </script><b>x</b> <!-- <script>` plus U+2028 - generated file has exactly 1 `<script` and 1 `</script>`; settings JSON round-trips the message unchanged (`<` written as `\u003c`).
- [x] Generated file has no external refs (only URL is the "Made with..." comment at the top).
- [x] Shop page script still passes `node --check`.
- [ ] Browser testing - not done by Dev (see below).

## Browser checklist
1. Open `obs/index.html` from disk in Chrome/Edge. No console errors. Preview scrolls "Welcome to our livestream!".
2. Change every control; the preview updates within a moment. Upload a JPG logo with a white background: white goes, logo shows before each message. Try "Same as text" and "Gap".
3. Reload: settings come back.
4. Click "Download overlay". Open `mkw-ticker.html` on its own (close the maker page first, Wi-Fi off): same ticker, nothing else on screen.
5. Type `</script><b>x` as a message, download, open: the text scrolls as typed, no bold, no broken page.
6. 375px wide (DevTools): no sideways scroll, buttons full width.
7. Shop page: nav "Free OBS ticker" and the new "Free: LED Scroller for OBS" section open the maker; maker's "Shop" / "Back to the MKW shop" / promo button go back.

## How MK tests in OBS
1. On the maker page pick strip height 120, type a message, add a logo, click Download overlay. Save to Documents.
2. OBS: Sources -> + -> Browser -> name "LED ticker" -> OK.
3. Tick "Local file", Browse, pick `Documents\mkw-ticker.html`. Width 1920, Height 120. OK.
4. Check: ticker scrolls, the scene shows through around the dots (see-through), no white or black box. Drag it to the bottom.
5. Make a new file with a different message and black LED board, save over the old one with the same name. In OBS double-click the source -> "Refresh cache of current page". The new message and black board show.
6. Watch for a minute: smooth scroll, CPU in OBS stats stays reasonable.

## Known limits
- The overlay uses system fonts (Segoe UI, then YaHei/PingFang for Chinese), not Inter, so it has no external refs. The preview uses the same fonts, so they match.
- Emoji are drawn as lit dots in the LED colour (same as LED Scroller dot mode).
- Very long text is cut at 30000 bitmap columns (the 1200-character limit keeps it below that).
- Width is fixed at 1920 in the steps; a 1280 stream needs the user to scale the source in OBS.
- Links use `../index.html` and `obs/index.html` (not `../` / `obs/`) so they also work when opened from disk.
- No dark mode toggle and no "Show on TV" button: the page follows the shop site look and is not shown on a TV.

## Ideas (not built)
- Square dots option (LED Scroller has it).
- Custom colour picker.
- Pause between loops, or continuous wrap with no empty gap.
- Live update in OBS without a new file (would need a local server; out of scope).
