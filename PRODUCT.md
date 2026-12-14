# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
The people who run the screen at the front of a room, mainly at **churches, schools and events** (all three matter equally, confirmed by MK 2026-12-14). They are usually volunteers or staff, not technicians: the church media volunteer at the PowerPoint laptop, the teacher running an assembly or exam, the event helper putting "Doors open" on the projector. They arrive wanting to know three things fast: does it do my job, does it run on my PC, and what does it cost.

A secondary visitor is a livestreamer who finds the free **LED Scroller for OBS** maker (`obs/index.html`) and may come on to the shop.

## Product Purpose
The shop page (`index.html`) sells two small Windows apps made by MK under the **MKW** name:
- **MKW Countdown**: a big, clear countdown on the screen before things start (to a time, or for N minutes). Latest v1.0.2.
- **LED Scroller**: a scrolling LED-style message that floats over PowerPoint, full screen or as a strip. Latest v2.1.

Each has a **Free** version (download from GitHub Releases) and a **Pro** version (USD 10 one time, sold on Gumroad). Success is a visitor who either **downloads Free** or **buys Pro**; both count equally (MK, 2026-12-14). The page has to make that choice easy and honest for each app.

## Positioning
- One-time USD 10 per app. No subscription, no account.
- Portable .exe, no install. Works offline; Pro needs internet once to activate, then never checks again.
- Built for the real front-of-room job: floats over PowerPoint (Pro for Countdown), see-through strip or corner box, keyboard shortcuts, nursery calls by check-in code rather than the child's name.
- Free versions are genuinely usable (with a small MKW badge), so visitors can try before paying.

## Operating Context
Visitors read the page on a phone (often after someone sends them the link) or on the Windows PC that will run the app. The apps themselves run on a Windows 10/11 PC driving a projector or TV, usually alongside PowerPoint. The download flow goes through GitHub Releases, where the visitor has to pick the right `.exe` under Assets (about 72 MB), and Windows SmartScreen warns "Unknown publisher" because the apps are not code-signed; the page must guide both steps.

## Capabilities and Constraints
- Static site: plain HTML/CSS/JS, no build step, no server, no tracking, no cookies, no third-party requests (fonts are self-hosted). Hosted on GitHub Pages at btimeay.github.io/mkw-site (public repo Btimeay/mkw-site).
- All shop links live in one `LINKS` block at the top of `index.html`, plus matching `data-link` buttons:
  - LED Download Free: github.com/Btimeay/led-scroller/releases/latest. LED Buy Pro: weemeng.gumroad.com/l/zbwbkl
  - Countdown Download Free: github.com/Btimeay/mkw-countdown/releases/latest. Countdown Buy Pro: weemeng.gumroad.com/l/teuff
- Must open straight from disk (double-click) as well as from the web.
- Windows only. One key = one PC. Refunds: not refundable except where law or Gumroad policy requires.
- Free vs Pro feature lists (current, factual):
  - Countdown Free: countdown to a time or N minutes, one logo, title, message at zero, optional beep, full screen on chosen screen, MKW badge. Pro adds: floats over PowerPoint (see-through strip or corner box), weekly schedule, rotating messages, colours/fonts/background, no badge. Shortcuts Ctrl+Alt+C start/stop, Ctrl+Alt+P pause.
  - LED Scroller Free: one logo, small watermark badge, full screen or strip. Pro adds: message playlist, schedule, up to 3 logos, fonts and styles, no badge.
- Open: contact email is still a placeholder ("email coming soon"). LED Scroller has no app icon yet.

## Brand Commitments
Name **MKW** (the current wordmark has a red "W"), but MK confirmed nothing visual is fixed for the redesign (2026-12-14): only the facts above (products, prices, links, versions) must stay. Voice so far: plain, short, honest sentences ("Demo only. The real app runs on Windows."). Copy may be rewritten, but claims must stay true.

## Evidence on Hand
- `img/icon-512.png`, `img/icon.png`, `img/favicon.png`: the MKW Countdown app icon.
- `img/countdown-fullscreen.png`: a real full-screen Countdown screenshot (used as the link-preview image).
- Live in-page demos exist today: a ticking countdown and a scrolling LED message over a fake PowerPoint slide.
- There are **no testimonials, user counts, reviews, logos of customers or press**. Do not invent any.

## Product Principles
1. **Try it, then decide.** Free and Pro sit side by side for each app; neither is hidden or pushed harder.
2. **Show the screen, not the pitch.** Visitors should see what appears at the front of the room before they read about it.
3. **No surprises.** Price, Windows-only, one key per PC, the GitHub download step and the "Unknown publisher" warning are said up front, in plain words.
4. **One job per section.** Each app gets its own clear answer: what it does, how it looks, how to get it.
5. **Small, fast, private.** No tracking, no outside requests, works from disk.

## Accessibility & Inclusion
Readers are often non-technical and some are older volunteers: large readable text, clear contrast, big tap targets on phones. Live demos must respect reduced motion (stop and show static text).
