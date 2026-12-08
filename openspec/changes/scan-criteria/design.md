# Design

## Approach
A tiny report addition + the seed of the recurring scan. The role titles live in `learning_roadmap.md` §8 as a `**Scan criteria — role titles:**` line; `build_scan_info()` returns just the titles; a new `<!--SECTION:scan_criteria-->` marker (open + close) inside a flex-headed info icon in the template. The recurring market-scan cron edits that §8 line when the titles evolve + republishes.

## Pieces (edited together — the publish-builder contract)
1. `learning_roadmap.md` §8: one `**Scan criteria — role titles used for the market scan (re-run every ~4 weeks):** <titles>` line after the skill table.
2. `publish_learning_roadmap.py`: add `"scan_criteria"` to `SECTIONS`; `build_scan_info(r)` finds the line and returns the text after the last `**`.
3. Template: the Cutting edge heading becomes a flex row with an inline ℹ️ `<details class="scan-info">` whose dropdown shows "Scan criteria" + the `<!--SECTION:scan_criteria-->` marker (both open and close — a lone open marker never matches the renderer's region regex, a real pitfall hit this session).

## Behavior
- The report is the **transparency + refresh mechanism**; the cron is the **source of refresh** (separate deliverable).
- Collapsed by default (native `<details>`); tapping the ℹ️ opens the dropdown. No library. Light theme tokens.