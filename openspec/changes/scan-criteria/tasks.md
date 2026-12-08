# Tasks

## Implement
- [x] 1.1 Add the `**Scan criteria — role titles:**` line to `learning_roadmap.md` §8.
- [x] 1.2 Add `build_scan_info()` + `"scan_criteria"` to `SECTIONS`/`BUILDERS` in `publish_learning_roadmap.py`.
- [x] 1.3 Template: ℹ️ info-icon `<details>` beside the Cutting edge heading containing the `<!--SECTION:scan_criteria-->` marker (open + close).
- [x] 1.4 Publish + verify titles render under the icon; template holds no role-title text.

## Test
- [x] 2.1 Headless probe: icon present, collapsed by default, expands on tap.
- [x] 2.2 `openspec validate --changes scan-criteria` clean; commit + push.

## Follow-on (separate deliverable)
- [x] 3.1 Build the recurring market-scan cron (role-title validation + 20-ad re-rank + sheet + §8 update + republish).