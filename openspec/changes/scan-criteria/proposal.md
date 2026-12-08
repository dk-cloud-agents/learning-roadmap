# Proposal

## Why
The "Cutting edge" section ranks skills from a recurring market scan. A reader can't tell **how** the ranking is produced — which job titles the scan searches for, and that it re-runs. D K wants the **scan criteria made transparent but clutter-free**: an **info icon** next to the Cutting edge heading reveals the current role titles used for the scan, worked into the recurring market-scan cron (step 1 of the scan validates/evolves those titles, step 2 re-ranks 20 new ads).

## What Changes
- The report shows a small info icon (ℹ️) beside the "Cutting edge" heading; tapping it expands a compact line listing the **scan criteria — the role titles** the market scan is currently searched under.
- Data-driven: the titles live in `learning_roadmap.md` §8 (a scan-criteria line), rendered by the publish builder — the recurring market-scan cron updates that line when the role titles evolve; the report follows on republish. No title text hardcoded in the template.

## Capabilities

### New capabilities
- `scan-criteria`: the report documents its own market-scan method — an info icon reveals the current role titles used (and by implication the recurring re-scan), kept in the data source and refreshed by the scan.

## Impact
- `learning_roadmap.md` §8: add a `**Scan criteria — role titles:** …` line.
- `publish_learning_roadmap.py`: a `build_scan_info()` builder reads that line; new `<!--SECTION:scan_criteria-->` marker.
- Template: an info icon (`<details class="scan-info">`) beside the Cutting edge label containing the marker.
- The market-scan cron (separately built) updates the §8 scan-criteria line + skill ranking on every run.