---
name: MKW
description: Two small Windows screen apps for churches, schools and events, sold from a station departures board.
colors:
  sign: "#ffc91a"
  sign-hi: "#ffd84d"
  on-sign: "#141517"
  on-sign-2: "#44391a"
  ground: "#141517"
  board: "#0b0b0c"
  flap-top: "#26272b"
  flap-bottom: "#1d1e21"
  rule: "#2a2b2f"
  text: "#f1efe8"
  text-2: "#bdb9ad"
  led: "#ff5a3c"
typography:
  display:
    fontFamily: "Barlow, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(42px, 5.4vw, 68px)"
    fontWeight: 800
    lineHeight: 1.08
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "Barlow, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(32px, 4.4vw, 52px)"
    fontWeight: 800
    lineHeight: 1.08
    letterSpacing: "-0.015em"
  title:
    fontFamily: "Barlow, Segoe UI, system-ui, sans-serif"
    fontSize: "clamp(24px, 2.3vw, 30px)"
    fontWeight: 800
    lineHeight: 1.1
  body:
    fontFamily: "Barlow, Segoe UI, system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 500
    lineHeight: 1.55
    fontFeature: "\"tnum\" 1"
  label:
    fontFamily: "Barlow, Segoe UI, system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.1em"
  button:
    fontFamily: "Barlow, Segoe UI, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 800
    lineHeight: 1
  flap:
    fontFamily: "Barlow Condensed, Barlow, Segoe UI, sans-serif"
    fontSize: "calc(var(--h) * .74)"
    fontWeight: 700
    lineHeight: "var(--h)"
rounded:
  flap: "4px"
  control: "6px"
  note: "8px"
  panel: "10px"
  board: "12px"
  icon: "14px"
spacing:
  gutter: "20px"
  row: "18px"
  block: "28px"
  column: "56px"
  section: "clamp(64px, 9vw, 112px)"
  field: "clamp(44px, 6vw, 72px)"
components:
  button-free:
    backgroundColor: "{colors.sign}"
    textColor: "{colors.on-sign}"
    typography: "{typography.button}"
    rounded: "{rounded.control}"
    padding: "0 22px"
    height: "52px"
  button-free-hover:
    backgroundColor: "{colors.sign-hi}"
  button-pro:
    backgroundColor: "transparent"
    textColor: "{colors.sign}"
    typography: "{typography.button}"
    rounded: "{rounded.control}"
    padding: "0 22px"
    height: "52px"
  button-free-on-sign:
    backgroundColor: "{colors.on-sign}"
    textColor: "{colors.sign}"
    rounded: "{rounded.control}"
  button-pro-on-sign:
    backgroundColor: "transparent"
    textColor: "{colors.on-sign}"
    rounded: "{rounded.control}"
  wordmark:
    backgroundColor: "{colors.on-sign}"
    textColor: "{colors.sign}"
    rounded: "{rounded.control}"
    padding: "0 12px"
    height: "44px"
  board:
    backgroundColor: "{colors.board}"
    rounded: "{rounded.board}"
    padding: "8px clamp(14px, 2vw, 26px)"
  flap-cell:
    backgroundColor: "{colors.flap-top}"
    textColor: "{colors.sign}"
    typography: "{typography.flap}"
    rounded: "{rounded.flap}"
    width: "20px"
    height: "30px"
  flap-cell-big:
    backgroundColor: "{colors.flap-top}"
    textColor: "{colors.sign}"
    typography: "{typography.flap}"
    rounded: "{rounded.flap}"
    width: "62px"
    height: "86px"
  plate:
    backgroundColor: "{colors.sign}"
    textColor: "{colors.on-sign}"
    padding: "20px 0"
    height: "112px"
  fact-ticket:
    textColor: "{colors.text-2}"
    rounded: "{rounded.flap}"
    padding: "4px 10px"
  panel:
    backgroundColor: "{colors.board}"
    textColor: "{colors.text}"
    rounded: "{rounded.panel}"
    padding: "20px 22px 14px"
---

# Design System: MKW

## Overview
**Creative North Star: "The Departures Board"**

The shop is a station concourse. A station-sign yellow field hangs at the top like the sign over the platform, and below it a near-black departures board is already running: each app is one row, its display flipping or scrolling, its name and one line of purpose beside it, and its two ways to get it in the row's own last column. Everything after the board repeats that grammar at a calmer pace: yellow plates name each app, dark board panels carry the facts, and yellow fields return for "Who it's for" and the closing call so the page alternates sign and board the whole way down.

Rank comes from the board's columns, cell counts and type weight, not from boxes, glows or gradients. The page is plain-spoken signage for volunteers in a hurry: large type, short lines, and every price and action stated in the same place each time. It rejects the dark SaaS hero-plus-feature-cards page, including the earlier black-and-red version of this site.

**Key Characteristics:**
- Yellow as whole fields (sign band, app plates, Who it's for, close), never as thin accents.
- A near-black board on a slightly lighter concourse, framed by a 2px inset rule.
- Split-flap cells with a hinge line and top and bottom halves for every live figure.
- One sans family (Barlow 500/700/800) for all reading; Barlow Condensed only inside flap cells and LED text.
- Two actions, always paired: solid = Download Free, outline = Buy Pro · USD 10.

## Colors
Two materials and one lamp: sign yellow, board black, and the LED Scroller's red dots.

### Primary
- **Station-Sign Yellow** (#ffc91a): whole fields (header sign band and hook, app plates, Who it's for, close), the Download Free button, flap characters and colon dots, board column heads, focus rings, selection, the Pro column head of the Free or Pro table.
- **Lit Sign** (#ffd84d): hover state of the solid yellow button only.
- **Sign Ink** (#141517): all text and controls sitting on yellow; inverts the buttons inside yellow fields.
- **Faded Sign Ink** (#44391a): supporting lines on yellow (hook lede, plate subtitles, Who it's for descriptions, close subline).

### Tertiary
- **LED Red** (#ff5a3c): the LED Scroller's dots and message (with a 0 0 8px glow at 65% alpha) and its placeholder icon. Nothing else.

### Neutral
- **Concourse** (#141517): page ground behind everything that is not a yellow field.
- **Board Black** (#0b0b0c): the departures board, Free or Pro table, get-it panels, OBS row and nursery note.
- **Flap Top** (#26272b) / **Flap Bottom** (#1d1e21): the two halves of every split-flap cell; the step-number tiles reuse #2a2b2f.
- **Board Rule** (#2a2b2f): 2px frames and dividers on dark surfaces.
- **Platform White** (#f1efe8): body and headings on dark.
- **Worn White** (#bdb9ad): secondary copy on dark (row purposes, captions, tickets, footer).

### Named Rules
**The Whole Field Rule.** Yellow appears as a field you could stand under, at least a full-width band or a solid button; a yellow hairline, underline or small accent bar is wrong. The only small yellow marks are signage furniture native to a board: flap characters, colon dots, list squares and the FAQ plus.

**The One Lamp Rule.** LED Red belongs to the LED Scroller's display and icon alone. No red buttons, links, badges or warnings anywhere else.

## Typography
**Sans:** Barlow (500, 700, 800), self-hosted from `fonts/`, falling back to Segoe UI and system-ui. A sturdy, slightly squared grotesque that reads like transport signage without imitating any real operator.
**Flap face:** Barlow Condensed 700, self-hosted, used only inside split-flap cells, the step-number tiles and the LED text. Figures stay aligned because the body sets `font-variant-numeric: tabular-nums` globally.

### Hierarchy
- **Display** (800, clamp(42px, 5.4vw, 68px), 1.08, -0.02em, max 17ch): the one hook headline in the sign band.
- **Headline** (800, clamp(32px, 4.4vw, 52px), -0.015em): app plate names; section heads run clamp(30px, 4vw, 46px) and the close headline clamp(34px, 5vw, 60px) at -0.02em.
- **Title** (800, clamp(24px, 2.3vw, 30px), 1.1): app names on board rows, Who-it's-for destinations, close-row names. Sub-heads (h3) are 800 at 22px.
- **Body** (500, 18px, 1.55; 17px under 760px): reading copy, capped near 36 to 65ch. Secondary lines run 17px; captions, tickets and fine print 14 to 15px, never below 14px.
- **Label** (700, 14px, 0.1em tracking, uppercase, yellow): board column heads only (Demo, App, For, Get it).
- **Flap** (Barlow Condensed 700, 74% of cell height, uppercase): every character in a flap cell.

### Named Rules
**The Board Speaks Uppercase Rule.** Uppercase belongs to the board: flap cells, LED text and the column heads. Everything a visitor reads as a sentence stays in sentence case.

## Layout
A single 1200px column (`min(1200px, 100% - 40px)`). The board is a four-column grid: a fixed 372px display column, app info (1fr), who it's for (0.9fr) and an auto "get it" column at least 212px wide holding the stacked buttons. At 1180px the For and Get it columns fold under the info beside the display; at 760px the row stacks display, info, full-width buttons, then purpose, and the column heads hide.

App detail sections split 1.15fr / 1fr (screenshot and what-it-does left; Free or Pro table and get-it panel right), collapsing to one column at 900px. Sections are separated by clamp(64px, 9vw, 112px); yellow fields pad clamp(44px, 6vw, 72px) top and bottom. Inside rows, rhythm is 18px rows, 28px column gaps and 8 to 10px between paired buttons. Every interactive target is at least 44px tall (buttons 52px).

## Elevation & Depth
Mostly flat with tonal layering: concourse, then board black, then flap halves. Frames are 2px inset rules, not borders. Two objects are lifted off the concourse because they are physical things hung in the space: the departures board and the screenshot or slide demo.

**Shadow Vocabulary**
- **Board hang** (`inset 0 0 0 2px #2a2b2f, 0 18px 40px rgba(0,0,0,.45)`): the departures board.
- **Screen hang** (`0 0 0 2px #2a2b2f, 0 14px 32px rgba(0,0,0,.4)`): the Countdown screenshot and the LED slide demo.
- **Rule frame** (`inset 0 0 0 2px #2a2b2f`): dark panels (Free or Pro table, get-it panel, OBS row, note).
- **Outline button** (`inset 0 0 0 2px #ffc91a`, or `#141517` inside yellow fields): the Buy Pro outline, drawn as an inset shadow so it never shifts layout.
- **LED glow** (`text-shadow 0 0 8px rgba(255,90,60,.65)`): LED text only.

## Shapes
Gently squared corners from a short scale: 4px for flaps, tickets and keys; 6px for buttons, the wordmark, nav targets and LED panes; 8px for notes; 10px for panels and screens; 12px for the board and OBS row; 14px for app icons. Every flap cell is cut by a hinge line in board black (2px on small cells, 3px on large), and its halves are rounded only on their outer corners. List bullets are 10px yellow squares with 2px corners, not dots. Ticket separators are 4px dots in #5d5a52.

## Components
**Buttons.** Solid and outline only, always as a pair. Download Free is solid Station-Sign Yellow with Sign Ink; Buy Pro · USD 10 is a 2px yellow inset outline with yellow text. 52px tall, 0 22px padding, 6px radius, Barlow 800 17px, no wrap. Hover lifts the solid to #ffd84d and tints the outline with yellow at 12%. Inside a yellow field both invert to ink (solid ink with yellow text; ink outline), hover to #2c2d31 and ink at 8%. Under 760px buttons go full width and stack. Transitions 0.2s on the house ease; none under reduced motion.

**Sign band and wordmark.** The header is a yellow field: the MKW wordmark is an ink plate (44px tall, 6px radius, Barlow 800 26px, 0.04em tracking, yellow letters), nav links are 44px ink targets that hover to ink at 9%. A 2px ink rule at 14% separates the band from the hook.

**Departures board (signature).** Board-black panel, 12px radius, board hang shadow. Yellow uppercase column heads over a 2px rule; rows divided by 2px #19191c. Each row: live display, app name (Title) with one-line purpose and a fact ticket, a "for" line in Worn White, and the stacked get-it buttons.

**Split-flap cell (signature).** Two halves (#26272b over #1d1e21) with a board-black hinge, yellow Barlow Condensed glyph. Small cells 20 x 30px with 2px gaps (label rows, padded to 17 cells); big cells 62 x 86px with 5px gaps and a two-square yellow colon. A change flips the top leaf down in 110ms ease-in, then the bottom leaf in 130ms on the house ease; label changes cascade 40ms per cell. Cells always land on the real value, and reduced motion sets values without flipping.

**LED display.** Near-black (#070707) pane with a 4px dot-mask overlay, red Barlow Condensed uppercase text scrolling linearly (14s on the board, 16s on the slide demo). Reduced motion stops it with the message parked at the left.

**Fact ticket.** A 4px-radius chip in #1c1d20 holding version, size and OS in Worn White 14px 700, separated by small dots.

**App plate.** Full-width yellow field 112px tall (96px on phones) with the 64px app icon (14px radius) and the app name as Headline plus a Faded Sign Ink subtitle.

**Free or Pro table.** Board-black table framed by the rule; Free head on #222327, Pro head on solid yellow with ink. Two equal columns split by a 2px inset rule; items separated by 1px #1c1d20.

**Get-it panel.** Board-black panel with the button pair, numbered steps (24px #2a2b2f tiles with yellow flap-face numerals) and small print in Worn White.

**FAQ.** Disclosure rows between 2px rules, 20px 700 questions, a yellow plus drawn from two 3px bars that rotates to a minus in 0.3s. Hover turns the question yellow.

## Do's and Don'ts
### Do:
- **Do** give yellow (#ffc91a) whole fields: sign band, plates, Who it's for, close.
- **Do** pair Download Free (solid yellow) and Buy Pro · USD 10 (yellow outline) in that order wherever an app can be got.
- **Do** put every live figure in split-flap cells set in Barlow Condensed 700 with a hinge line.
- **Do** frame dark panels with a 2px inset rule (#2a2b2f) on board black (#0b0b0c).
- **Do** keep targets at least 44px and buttons 52px, full width on phones.
- **Do** stop every flip and scroll under reduced motion and show the static value.
- **Do** self-host every font from `fonts/`; no outside requests.

### Don't:
- **Don't** use yellow as a thin accent, underline or hairline divider.
- **Don't** use LED Red (#ff5a3c) outside the LED Scroller display and its icon.
- **Don't** build the dark SaaS hero with a grid of feature cards, glows or gradients.
- **Don't** set sentence copy in uppercase; uppercase is for flaps, LED text and board column heads.
- **Don't** add a third button style or push one action harder than the other.
- **Don't** bring in a third type family; Barlow and Barlow Condensed cover everything on this world's surfaces.
