# Project rules

## Versioning of index.html

- Never overwrite a previous version.
- Before any change to `index.html`, save the current `index.html` as a new file `index_vN.html`, where N is the next free number (check which `index_vN.html` files exist).
- Then make the changes in `index.html`, so `index.html` is always the newest version.
- Never edit or delete the `index_vN.html` files.

## Design (SafeFrame design system v2)

The app is called **SafeFrame** (top bar and browser tab title). Every change must keep this look. The source of truth is the Figma file "Kurs – SafeFrame", page `Design system v2 (06.12)`: screens 01–06 in dark and light, components in `Components – dark navy` and `Components – light warm`, variables in the collection `SafeFrame v2`. The colours are defined once as CSS variables in `index.html` (dark values in `:root`, light values in `[data-theme="light"]`); use the variables, don't add new colours. Never use CKEditor colours or materials.

### Colours

| Use | Dark | Light | Variable |
| --- | --- | --- | --- |
| App background | `#141229` | `#F7F6F4` | `--bg-app` |
| Solid panels | `#1C1A33` | `#FFFFFF` | `--bg-panel` |
| Stage card: video and timeline (video loaded) | `#131212` | `#131212` | in `.stage` rule |
| Cards (glass in dark) | white 6% | `#FFFFFF` | `--bg-glass` |
| Rows in cards | white 7% | `#F7F6F4` | `--bg-row` |
| Inputs, inactive pills, tab track | `#2A2656` | `#EFEEEA` | `--bg-field` |
| Dividers | `#2C2858` | `#E2E2DE` | `--line` |
| Outlines, frame edge, field hover | `#403B75` | `#CFCFCA` | `--line-strong`, `--bg-field-hover` |
| Card outline | white 14% | `#E2E2DE` | `--line-glass` |
| Main text | `#FFFFFF` | `#0B0B0B` | `--text` |
| Secondary text (labels, hints) | `#A3A0C2` | `#6B6B6B` | `--text-dim` |
| Small blue text (eyebrows, links) | `#7C8CFF` | `#3042EE` | `--text-accent` |
| Problem text | `#FF6F6F` | `#D7192C` | `--text-warn` |
| Action blue | `#3042EE` | `#3042EE` | `--accent` |
| Text on blue | `#FFFFFF` | `#FFFFFF` | `--accent-ink` |
| Problems (dots, frame outlines, labels) | `#FF6F6F` | `#FF6F6F` | `--warn` |
| Text on red | `#000000` | `#000000` | `--warn-ink` |
| Secondary button | `#D9D9D9` | `#FFFFFF` | `--light` |
| Text on secondary button | `#000000` | `#0B0B0B` | `--light-ink` |
| Info dot | `#A3A0C2` | `#8A8A8A` | `--info` |
| Brand violet (mark only) | `#8A3BE0` | `#8A3BE0` | `--brand-violet` |

Dark is "dark navy" (Figma frame `Components – dark navy`, node 61:91). Since 16.12.2026 the dark navy is more muted: app background `#141229` (was `#151236`), panels `#1C1A33` (was `#1E1A45`). The Figma variables still have the old values until they are updated. Light is "light warm" (frame `Components – light warm`, node 143:628). Problem text in light mode stays `#D7192C`, because `#FF6F6F` on a light background is too pale for text.

### Colour rules

- **Blue = action.** Blue is used only for: the main button (Play, Choose video, Run check), the active tab and active toggle, slider fills, the playhead and progress bar, focus rings, the selected row outline, the selection outline on the frame, and the OK dot (Pass). Text on blue is white.
- **Red = problems only.** Red dots, red outlines of problem areas on the frame, red labels on the frame (black text), red issue dots on the timeline. Never on buttons or controls.
- **Grey = information.** Info rows (for example "Length 0:24") and neutral marks use the grey dot.
- **Violet only in the big mark on the welcome drop card** (and video boards). The logo in the top bars (landing, welcome, app) is one colour: the text colour (white in dark, black in light).
- No other accent colours. No gradients in the app (except the hard-edged slider fill). No glows, no grid backgrounds, no emojis, no decorations.
- The video frame shows the video as it is: it never changes with the theme (dark video stays dark in light mode). The empty upload frame is interface, so it follows the theme.
- The stage card (the video and the timeline under it) is a neutral near-black `#131212` in both themes, as in video editors (Premiere) and YouTube Studio: a tinted or light surround changes how the video looks (decision 16.12.2026). In light mode the stage uses the dark theme values (labels 250 / 340, frame edge, time, timeline), so they stay readable.

### Effects (the only exceptions)

- Glass cards in dark mode: `background: rgba(255,255,255,.06)`, `border: 1px solid rgba(255,255,255,.14)`, `backdrop-filter: blur(40px)`. In light mode cards are flat `#FFFFFF` with a 1px `#E2E2DE` outline.
- Shadow only on the selected element (selected issue row, active tab, active safe-zone row): `box-shadow: 0 6px 18px -2px rgba(23,31,89,.16), 0 1px 3px rgba(0,0,0,.06)`.

### Theme

- Dark and light mode. A theme toggle (sun / moon pill) sits at the end of the top bar. The active mode is a blue circle with a white icon.
- On first visit the app follows the system setting; the choice is remembered in the browser (localStorage).

### Top bar

- Left: the logo exactly as on the landing: pixel mark 15 × 24 in the text colour, 10px gap, "SafeFrame" in Geist 600 20px. Bar 64px high (60px below 640px). Logo left edge as the landing `.wrap`: 72px (40px below 1200px, 20px below 640px), so the logo does not move between landing, welcome and app. Then `1080 × 1920 · 9:16` in mono, secondary colour.
- Right: status, save note, New check (outline pill), theme toggle.
- Status is calm: regular weight, secondary colour, 8px dot before it. Problem: red dot + "Covered: …" with only the apps that cover text (the same as the safe-zone rows), or "Outside safe frame" when text breaks 250 / 340 / 90 but no app covers it. OK: blue dot + "Safe zones clear: YouTube, TikTok, Reels". Empty state: only "Your files stay in this browser".

### Welcome screen (screen 00)

- Figma frame `00 Welcome – start · light · poprawki` (node 131:1663). It lives in `index.html` as `#welcome`, a full-screen layer over the app.
- It shows when no video or image is loaded, and again after New check. With a saved video the app opens directly.
- The logo in the app top bar opens the welcome screen and keeps the video, subtitles and report. Then the main button says "Back to your check" and returns to the app. New check clears everything and opens the welcome screen. A new video that replaces the previous one also starts a fresh check (subtitles, headline, end card are cleared); subtitles added before the first video stay.
- It is a brand surface: the mark in the drop card is violet, "Short" in the headline is coral `#FF6F6F` in both modes (as on the landing, since 16.12.2026), and the drop card has the same background as the demo stages on the landing: the blurred blue and pink photo `landing/img/mood-books.jpg`, which drifts and turns a little (only transform, off with reduced motion; since 16.12.2026). These are allowed only here, never in the app.
- Start a check and the drop card open the file picker. Try a sample Short loads the sample. Dropping a file anywhere loads it.
- Below 1024 px wide (and on a phone): one column, no drop card. From 1024 to 1200 px the card is 380 wide and the headline 56 px.
- Footer at the bottom, as on the landing: "Safe zones for vertical Shorts.", a link "About SafeFrame" to the landing (`landing/`) and "Made in the Product Lab AI course · 2026". The app logo still opens the welcome screen, not the landing (decision 16.12.2026).

### Shapes and layout

- Max width 1440 for the app and the welcome screen: on wider screens they stay in the middle. On the welcome screen the top bar stays at the top and the content (at most 744 high) sits 12px under it; extra height stays empty below. The logo lines up with the left edge of the text, the theme toggle with the right edge of the drop card.
- Desktop (1280 wide): stage card (frame + timeline) 896 wide, panel 348 wide, 12px between cards. Cards: 20px corner radius, 16px padding.
- Panel from top: Play / Loop card, tabs Report / Checklist / Rules, then the tab content. The heart of the app is the verdict card (Pass / Needs fixes) with the issues list; each issue shows the exact second and clicking it jumps the video there.
- Editing (Background, Text, Subtitles, Animation, Timing, safe-zone rows) stays, as collapsed cards under the tab content, built from the existing components (Input, Slider, Safe zone row).
- All buttons, tabs and toggle groups are pills (`border-radius: 999px`).
  - Primary: blue background, white text.
  - Secondary: `--light` background with dark text.
  - Outline: thin `--line-strong` outline, text colour. On white or light backgrounds (light mode rows, the empty upload frame) a secondary button is always Outline, because the white one disappears.
  - Tabs: `--bg-field` pill track; the active tab is a blue pill with white text.
- Rows (issues, rules, checklist, safe zones): `--bg-row`, 12px radius. Inputs: `--bg-field`, 10px radius, blue border on focus. Colour swatches are circles. Thin 1px `--line` dividers inside cards.
- The 9:16 frame is always the most important thing on the screen: centred in the stage card, with nothing overlapping it except the on-frame editing aids and problem labels.
- Phone (below about 900px): top bar with the mark, theme toggle and New check; the stage on top at full width; tabs and the report under it. Note under the report: "Editing text and animation works best on a computer."

### Type

- Interface and headings: **Geist** (since 15.12.2026; Space Grotesk was too heavy). The look follows the Paper website: light, tight headings, hierarchy by colour, not by weight.
- Numbers only (times, px, limits, counters, sizes like `1080 × 1920`, labels on the frame): **JetBrains Mono**. Group titles, eyebrows and Auto / Manual tags use Geist.
- **Space Grotesk** stays only as a font choice for the video headline. The welcome headline uses Geist 500, 64px, line height 1.04, letter spacing −4.5%, as on the landing (since 16.12.2026). The "SafeFrame" name in the top bars uses Geist 600.
- All three fonts are included as woff2 files in the `fonts/` folder next to `index.html` (OFL licence), so the app works offline. No font downloads from the internet.
- Weights: body 400, buttons, tabs and headings 600, the welcome headline 500, no 700. Headings have negative letter spacing (verdict −3%, section heading −1.5%).
- Sizes (from Figma text styles): Heading/L 28 (verdict), Heading/M 20, Section heading 15 semibold, Body 13 regular, Label 12 secondary colour, Button 14 semibold, Group title 11 uppercase +4% letter spacing secondary colour, Number mono 13, Small mono 11.

### Words

- The verdict is "Pass" or "Needs fixes". Say "post", not "ship". Problems are "issues".
