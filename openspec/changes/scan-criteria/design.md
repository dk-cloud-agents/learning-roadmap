# Design

## Approach
One spec, three cooperating pieces: the **§8 data source**, the **report transparency** (info icon), and the **recurring automation** (scheduled job + deterministic updater). The cadence, role-title validation, and re-rank are behaviors of the job/updater — not the report claiming a schedule.

## 1. Data source
`learning_roadmap.md` §8 holds the skill table (Skill | % PO | % AI-eng | Dot | Building step | Why) plus a `**Scan criteria — role titles used for the market scan (re-run every ~4 weeks):** <titles>` line. The cron/updater edits both; the publish builder reads them.

## 2. Report transparency (info icon)
- Template: the Cutting edge heading becomes a flex row with an inline ℹ️ `<details class="scan-info">` whose dropdown shows "Scan criteria" + a `<!--SECTION:scan_criteria-->` marker (BOTH open and close — a lone open marker never matches the renderer's region regex, a real pitfall hit earlier).
- `build_scan_info(r)` returns the titles after the last `**` on the §8 scan-criteria line.

## 3. Recurring automation
- **Scheduled job** (`hermes cron`, every ~4 weeks): an agent job that performs the two steps using web tools (search + extract, retry + portal-rotation when LinkedIn blocks) and the task/updater scripts, then reports to D K honestly.
- `scripts/market_scan.py` (**deterministic updater**): consumes `/opt/data/market_scan_latest.json` `{snapshot_date, role_titles?, ads:[{group,title,company,url,text}]}`; re-tallies the fixed 19-skill vocabulary (PO/PM vs AI-engineer groups); updates the Google Sheet (`Skills ranked` rewrite, `Trend` append block, `Role matrix` rewrite); recomputes the top-3; patches §8 (a friendly-name alias map bridges the vocabulary name to the §8 display name — a real pitfall that would otherwise rebuild rows instead of updating %), preserving tracked skills' building steps and adding a define-placeholder for a genuinely new top-3 skill; rewrites the scan-criteria line when titles change. Deterministic: same input → same output.
- The job then runs `publish_learning_roadmap.py` and verifies the served page.

## Behavior
- The cron is the **cadence owner**; the report only reflects whatever the last run wrote to §8.
- Collapsed-by-default info icon (native `<details>`), light theme tokens, no library.
- Implementation is gated on D K's approval of this spec.