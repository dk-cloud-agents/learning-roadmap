# Design

## Ledger schema (`/opt/data/learning_media.md`)

The `## Consumed & counted` table gains a 6th column `Tags` after `Why it counted`:

`Date | Title | Medium | Source / Link | Why it counted | Tags`

- Fixed vocabulary: `Inception`, `Build`, `Test`, `Ship/Maintain`.
- Multi-tag: comma-separated in one cell (e.g. `Build, Test`). Empty cell = untagged.
- Backfill: apply the proposed allocation from the spec to the 6 existing counted rows.

## Builder (`publish_learning_roadmap.py` → `build_learning_media()`)

1. **Parse:** the existing `rows_from()` already splits on `|`; add a 6th cell `tags = r[5] if len(r) > 5 else ""`. Split on `,`, strip, filter empties.
2. **Why-line:** emit `r[4]` (Why it counted) as a muted `<span class="why">…</span>` line under the title inside the `<li>`; skip when empty.
3. **Chips:** for each tag, emit `<span class="tag">Tag</span>`; reuse the existing card's design language (small badge-like chip, muted/done styling — NOT a new palette). No chips when tags empty.
4. **URL hygiene stays:** keep the fixed URL regex (`https?://[^\s;)]+`) from the 05.12.26 fix — no regression.
5. **Metric untouched:** `media_count()` counts `<li>` items, unaffected by chips/why-line.

## Template (`learning_roadmap_diagram.html`)

Add minimal CSS for `.why` (muted, small, no uppercase — unlike `.charttitle`-style labels) and `.tag` (pill with the existing badge colors, e.g. the `.pct done`/`.live` token family). No layout or section changes; continuity-first per the DESIGN_GUIDE practice (Lars' report is light Notion-style — light theme, existing card/badge styles).

## Test approach

Fixture-test the builder in a scratch script (in-memory ledger rows: single-tag, multi-tag, untagged, empty why) before touching the real ledger; then run the real publish and verify the served page contains the chips + why-line; regression-check that the other portfolio cards and the metric are unchanged.
