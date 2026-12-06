# Design

## Approach
A pure theme swap: replace the `<style>` block of the canonical template `/opt/data/learning_roadmap_diagram.html` with the Hung-token stylesheet — the exact CSS already review-approved in the mockup (`/opt/data/mockups_lars/lars_hung_style.html`). The `<body>` markup, section markers, data markers, JS, and responsive media query are untouched (the media query is re-tokenized only).

## Token mapping (Notion-style -> Hung's DESIGN_GUIDE)
- Font: `Inter`/`Newsreader` → the system stack `-apple-system, ...Roboto...`.
- Header: navy gradient → `#1aa263` green band (Hung's status header); metric at Hung's scale (92px/800 number, 32px/700 goal); collapse rules match Hung's (avatar 42, tagline hidden).
- Body/page: white `#1f2421` text, `padding-top: 340px`, one white `.page` card with `border-top-left/right-radius: 24px`.
- Ink `--ink` → `#1f2421`; muted → `#8a8f8a`; faint → `#a5aba5`; status green → `#16a34a` (bg `#eef7ee`), red → `#e0553f` (bg `#fdf0ee`), neutral → `#8a8f8a` (bg `#f3f4f3`); lines/divider → `#e6e8e6`; chips → `#d8dcd8` borders; accent (`#1f2421`) for next-step numbers.
- Section + card labels → Hung's uppercase micro-label (10px/800, letter-spacing 1.3px, `#8a8f8a`).

## Implementation steps
1. Apply the approved stylesheet to `learning_roadmap_diagram.html` (swap the `<style>` block).
2. Render + headless-browser probe: header green/white metric, content card present, sections render, collapse rule in place.
3. Run `publish_learning_roadmap.py`; verify the served page is re-tokenized (green header, white card, metric) and content is intact.
4. Commit + push; record real evidence.

## Test approach
Headless probes (getComputedStyle on header bg/text, metric text), a full-page render for visual confirmation, and served-page grep for the new tokens + intact section markers.