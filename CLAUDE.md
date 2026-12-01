# Home Organizing Intake

A one-page intake app for a home organizing business. A potential client answers 17 questions on their phone, reviews them, then taps "Copy my answers" and texts or emails them to the organizer. The organizer pastes that message into the review page (`#review`) to see the answers laid out by section.

Live site (GitHub Pages, case-sensitive): https://liz5tone.github.io/Organizing-intake/
Organizer review page: https://liz5tone.github.io/Organizing-intake/#review
Kondo-style version: https://liz5tone.github.io/Organizing-intake/kondo.html (review: kondo.html#review)

## Files

- `index.html` — the original intake app: HTML, CSS and JavaScript in one file. No build step.
- `kondo.html` — a second version built on Marie Kondo's approach (vision first, commit to tidying all at once, by category in her order, keep what sparks joy, storage last). Same design and code as `index.html`; only the questions, wording, localStorage key (`tidy-intake-joy-v1`) and answer code (`JOY1:…:END`) differ. Its review page is `kondo.html#review`. Shared fixes to layout or code should go into both files.
- `docs/` — an exact copy of `index.html` and the icons, so the site works whichever Pages folder is selected. After any change, copy the files again: `cp index.html kondo.html icon.svg icon-32.png icon-180.png docs/`
- `icon.svg`, `icon-32.png`, `icon-180.png` — app icon (orange hanger on green). The PNGs are rendered from the SVG.

## How it works

- Questions live in the `S` array near the top of the script (six sections). Question types: `text`, `long`, `one` (pick one), `multi` (pick all that apply), `scale` (1 to 5). `other` adds a "Something else" box; `more` adds a follow-up box shown when the answer isn't the first option.
- Answers are saved in the client's browser (localStorage key `tidy-intake-v1`) until they send them. Nothing is stored on a server.
- The copied message ends with a code, `TIDY1:<base64 JSON>:END`, which the `#review` page decodes. Keep that format if you change the questions, or older messages won't decode.
- The welcome screen shows a three.js scene (three r128 from cdnjs): a hanger is hung on a rod, clutter hops onto a shelf, papers are scanned into a tray. It plays once, then holds still. Without WebGL, or with reduced motion on, it shows the final frame or the SVG tile illustration.

## Design

- Whimsical but classy: soft peach page (`#fff3e8`), near-black text (`#111`), kelly green `#1f6b33`, yellow `#ffd23f`, orange `#ff8a1f`.
- Headings in DM Serif Display, body in Jost. Black-and-white stripe under the header.
- High contrast matters (the organizer asked for it for clients with vision limitations): keep answer boxes white with dark outlines, body text 17–18px or larger.
- Owner preferences: animation plays once, not on a loop; no polka dots on the welcome screen; one example under "What frustrates you most?" with no highlight.

## Publishing

Commit and push to `main`. GitHub Pages redeploys in about a minute.
