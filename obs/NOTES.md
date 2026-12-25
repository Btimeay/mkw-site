# NOTES - LED Scroller for OBS (free overlay)

Brief: `studio/briefs/obs-overlay.md` (GO by MK 2026-12-12, backlog #7).

## What is in the folder
- `index.html` - the maker page: controls, live preview, "Download overlay", OBS steps, LED Scroller promo. All CSS/JS inline. Uses `../fonts/` Inter for headings.
- The overlay file `mkw-ticker.html` is made in the browser (no server). `buildOverlay()` joins a small HTML shell, the `mkwTicker()` engine (copied from the page with `toString()`), and the settings as JSON with the logo as a data URL. The preview iframe runs the exact same string, so preview = download.
- Engine: LED Scroller's dot renderer (text bitmap at `rows` high -> lit dots, round dots, glow, unlit dots on the black board, logo next to text, logo "original" or "same as text"), plus its logo white-background removal and trim. Scroll is time-based (rAF + delta, capped at 60 ms).

## Upgrade 2026-12-12: Look, Style, Font (approved by MK)
- **Look**: LED dots (default, unchanged) or Smooth text.
- **Style** (Smooth only): Plain, Neon glow (glow colour drawn 3 times with shadowBlur 0.12/0.3/0.6 x font size, then text colour on top), Outline (stroke in outline colour, then fill).
- **Glow / Outline colour** swatches show only for Neon / Outline. The LED colour control is labelled "Text colour" in Smooth; "Dot size" becomes "Size" (text height: Small/Medium/Large = 60/80/100% of the LED text height); "Black LED board" reads "Black" (plain black, no unlit dots).
- **Font** (both looks): Inter Bold, Bungee, Pacifico, Press Start 2P (bundled, latin subset, in `fonts/<name>/` with LICENSE.txt) and Windows system fonts Arial Black, Impact, Comic Sans MS, Segoe UI (default, same as before).
- Bundled font: the maker fetches `fonts/...woff2`, converts to base64 and puts ONLY that font in the overlay as a `data:font/woff2;base64` @font-face. The preview iframe gets the same string. If fetch fails (page opened from file://), the overlay uses Segoe UI and the page shows a note under Font.
- The overlay waits for `document.fonts.load` (and the logo) before building.
- Smooth renderer: layout in device pixels (devicePixelRatio, max 2), drawn lazily into 1024 px wide tiles that are cached while on screen. Same time-based scroll and loop as LED. Logo drawn smoothly before the text; "Same as text" tints it with the text colour; in Neon the logo gets the glow too.
- Footer has the font licence line.

## Controls
Messages (one per line, max 1200 characters), logo (optional), logo colour (original / same as text), between messages (logo / gap), LED colour (red, amber, green, blue, white), dot size (small / medium / large = 30 / 22 / 16 rows), speed 1-15, direction, background (see-through / black LED board), strip height (80 / 120 / 160 / 200, used for the OBS steps and preview shape). Settings are saved in localStorage.

## Tested for the upgrade (by Dev, 2026-12-12)
- [x] `node --check` on the maker script and on the script of a generated file - pass.
- [x] Message `Hi </script><b>x</b> <!-- <script>` + U+2028: generated file has 1 `<script` / 1 `</script>`; message round-trips.
- [x] Bungee file contains `data:font/woff2;base64` with the full font; no external URL (only the "Made with" comment). System font file has no @font-face.
- [x] Headless Edge render of the generated file (Bungee, black): Smooth neon (white + blue glow) and LED dots both draw. Not a real browser test.
- [ ] Browser testing by MK (list below).

## Upgrade browser checklist
1. Serve over http (e.g. GitHub Pages or a local server) and open `obs/index.html`. Font buttons show in their own fonts.
2. Smooth text + Neon, white text, blue glow, Bungee: looks like the reference. Try Plain and Outline (black outline on white). Glow/Outline colour row hides for Plain and for LED dots.
3. Each font in both looks; Size Small/Medium/Large; logo with "Original" and "Same as text"; both directions; Gap/Logo separator; see-through and Black.
4. Download with Bungee, open the file offline: Bungee shows. Download with Impact: Impact shows.
5. Open `obs/index.html` from disk, pick Bungee: note appears and preview uses Segoe UI.
6. DevTools phone size (375 px): font buttons wrap, no sideways scroll.
7. OBS: smooth neon at 120 high, check it scrolls smoothly and CPU is fine.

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
- System fonts (Arial Black, Impact, Comic Sans MS, Segoe UI) are only named; on a PC without them the browser falls back. Chinese falls back to YaHei/PingFang.
- Bundled fonts are the latin subset only; other characters fall back to system fonts.
- Bundled fonts need the maker page served over http(s); from file:// the overlay gets Segoe UI (note shown).
- Neon glow and Pacifico's tall letters can be clipped at the top/bottom of the strip at Size "Large".
- A bundled font adds about 17-43 KB to mkw-ticker.html.
- Emoji are drawn as lit dots in the LED colour (same as LED Scroller dot mode).
- Very long text is cut at 30000 bitmap columns (the 1200-character limit keeps it below that).
- Width is fixed at 1920 in the steps; a 1280 stream needs the user to scale the source in OBS.
- Links use `../index.html` and `obs/index.html` (not `../` / `obs/`) so they also work when opened from disk.
- No dark mode toggle and no "Show on TV" button: the page follows the shop site look and is not shown on a TV.

## Rest after each round (2026-12-25)
- `rest` in seconds (0/10/60/300/600, default 0). After one full round the whole strip, black board included, is see-through until the rest is over. Counted by the clock, not by frames, so it also runs while OBS hides the source. The preview caps it at 3 s.
- Saved under its own key (`mkw-obs-ticker-rest`), and a tab that only follows another tab doesn't save. Otherwise a tab still open on the older version and a new tab overwrite each other non-stop.
- A scene switch does not start a round early, on purpose: it would show the ticker at every switch.

## Ideas (not built)
- Custom glow strength slider; more bundled fonts.
- Square dots option (LED Scroller has it).
- Custom colour picker.
- Continuous wrap with no empty gap.
- Live update in OBS without a new file (would need a local server; out of scope).
