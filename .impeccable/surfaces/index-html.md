---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Shop page (index.html)

- **Scope:** full redesign of the shop page `index.html`. The OBS maker (`obs/index.html`) is out of scope for now and should later inherit this world.
- **Mode:** Persuade.
- **Audience:** front-of-room helpers at churches, schools and events (equal weight), often non-technical, reading on a phone or on the PC that will run the app.
- **Job:** understand both apps fast and either Download Free or Buy Pro (equal success).
- **Belief to land in seconds:** "This is easy, even for me."
- **Feels wrong if:** tech-startup slick, too busy or long before the action, cheap or amateur.
- **Proof on hand:** live demos (countdown, LED message), real Countdown icon and full-screen screenshot. No testimonials or counts; invent none.
- **Constraints:** facts and links in PRODUCT.md; static, no external requests, opens from disk; reduced motion stops demos; phone-first readability, 44px+ targets.
- **Build path:** code-led (no image generation). Chosen sketch: `.impeccable/mocks/decision/assigned.html`.

## Direction contract

**THESIS:** The shop is a station departures board: each app is a row whose display is already running, with Download Free and Buy Pro in the row's own "get it" column. It refuses the dark SaaS hero-plus-cards page (and the current black-and-red version of it).

**OWN-WORLD:** Station-sign yellow (#ffc91a) owns about a third of every viewport as whole fields (sign band, hook field, section heads), never thin accents. A near-black board (#0b0b0c on #141517) with split-flap cells (hinge line, top/bottom halves) carries the live displays; off-white (#f1efe8) body text; the LED Scroller's red dots (#ff5a3c) are the only other colour. One heavy sans for signage, a mono for flap digits. Rank comes from the board's columns and cell counts, not from boxes. Each row carries a small fact ticket (version, ~72 MB, Windows 10/11). Buttons: solid yellow = Download Free, yellow outline = Buy Pro · USD 10.

**STORY:** Visitor sees a board already "running" their kind of moment (Service starts in / Doors open in / Exam ends in), reads one line per app, sees both prices and both actions on the same row, then scrolls to per-app detail (what it does, Free vs Pro, download help incl. GitHub Assets + "Unknown publisher"), who it's for, and questions. They leave having downloaded or bought.

**FIRST VIEWPORT:** Yellow field top ~35%: MKW wordmark + nav in the sign band; headline "Clear screens before things start." with one supporting line. Below, the black departures board with two rows: MKW Countdown (04:59 flipping digit by digit, the label cycling Service / Doors / Exam) and LED Scroller (red-dot message scrolling), each ending in Download Free and Buy Pro · USD 10. A one-line strip: free to try, USD 10 once, no subscription, Windows 10/11, offline. Phone: rows stack; display, name, then full-width buttons.

**FORM:** Departure board (split-flap station signage), grounded direction 7 of 7. seed:6c9bc05fcc6a3094. Signature interaction: split-flap flips on the countdown digits and the rotating label; LED row scrolls; both stop and show static text under reduced motion.

**FINISH:** "unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance"

## Open decisions
- Contact email still a placeholder.
- No LED Scroller icon yet.
