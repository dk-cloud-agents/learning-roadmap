# Proposal

## Why
The "Cutting edge" section ranks skills from a recurring market scan. D K wants that scan to be **real and transparent**: it must run on a recurring cadence, re-rank fresh job ads, and surface **how** it runs (the role titles it searches under). This change specifies the whole loop as one spec — the recurring automation **and** the in-report transparency — so the cadence is a tested behavior, not a page promise.

## What Changes
- **Recurring market-scan job** (`every ~4 weeks`): a scheduled job that (1) **validates the role titles** — confirms the current scan-criteria titles still match how the market names AI/agentic PO + forward-deployed AI-engineer roles in Germany/EU, adopting them if they've evolved — and (2) **re-ranks ~20 fresh postings** (≥10 PO/PM) into the Google Sheet (`Trend` append + `Skills ranked` + `Role matrix`) and the report's `Cutting edge` source.
- **Deterministic updater**: given an extraction JSON, re-tallies the fixed skill vocabulary, **preserves D K's building-step text** for tracked skills (updates only the %), adds any new top-3 skill with a "define building step" placeholder, writes §8, and republishes the report.
- **Info icon in the report**: a small ℹ️ beside the Cutting edge heading reveals the current scan criteria (role titles); the info icon travels with the refreshed data.
- Data-driven throughout: `learning_roadmap.md` §8 is the source; the template holds only markers/styling — no role-title or skill text hardcoded.

## Capabilities
- `scan-criteria` (expanded): the report documents its own market-scan method (info icon), AND a recurring scheduled job + deterministic updater keep the ranking current and transparent.

## Impact
- `learning_roadmap.md` §8: `**Scan criteria — role titles:**` line + the skill table.
- `publish_learning_roadmap.py`: `build_scan_info()` + `<!--SECTION:scan_criteria-->` marker.
- Template: ℹ️ info icon beside the Cutting edge heading.
- `scripts/market_scan.py`: deterministic updater (tally → sheet → §8 → republish).
- A scheduled cron job (every ~4 weeks) running the two steps.
- **Implementation is NOT yet approved — this spec defines it first.**