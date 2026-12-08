# Tasks

> Status: ** spec — implementation NOT approved. D K rejected the pre-spec build (08.12.26) because the recurring scan was not covered. These tasks define the approved-scope build; none are done until the spec is approved and D K accepts.

## A. Report transparency (info icon)
- [ ] A.1 Add the `**Scan criteria — role titles:**` line to `learning_roadmap.md` §8.
- [ ] A.2 `publish_learning_roadmap.py`: `build_scan_info()` + `"scan_criteria"` in `SECTIONS`/`BUILDERS`.
- [ ] A.3 Template: ℹ️ `<details class="scan-info">` beside the Cutting edge heading with the `<!--SECTION:scan_criteria-->` marker (open + close).
- [ ] A.4 Publish + verify titles render under the icon; template holds no role-title text.

## B. Recurring automation
- [ ] B.1 `scripts/market_scan.py` — deterministic updater: extraction-JSON → tally (19-skill vocabulary, PO/PM vs AI-engineer) → Google Sheet (Skills ranked rewrite + Trend append + Role matrix) → §8 patch (alias map preserves building steps; define-placeholder for new top-3; scan-criteria rewrite) → republish.
- [ ] B.2 Scheduled cron job (`every ~4 weeks`) performing the two steps: role-title validation (adopt evolved titles) + fresh ~20-ad re-rank (≥10 PO/PM), then the updater + republish + served verification.

## C. Test
- [ ] C.1 Execute the test plan (below) and fill real results.
- [ ] C.2 `openspec validate --changes scan-criteria` clean; commit + push.

## Gate
- [ ] D.1 D K approves the spec; then implement B/A and re-file results under the approved scope before any acceptance.