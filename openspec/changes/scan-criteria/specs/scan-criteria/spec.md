# scan-criteria Specification

## ADDED Requirements

### Requirement: Info icon reveals scan criteria
The "Cutting edge" section SHALL carry a small info icon beside its heading that, when tapped, reveals a compact note: the **role titles** the market scan searches under. The note SHALL stay collapsed by default so the section headline stays clutter-free.

#### Scenario: Info icon shows the tracked role titles
- **WHEN** the roadmap publishes
- **THEN** an info icon appears next to the "Cutting edge" heading; tapping it reveals the **scan criteria — role titles** currently used (data-driven), and it is collapsed by default (`details.open === false`)

### Requirement: Data-driven, refreshed by the recurring scan
The role titles shown SHALL come from `learning_roadmap.md` §8 (a `**Scan criteria — role titles:**` line), rendered by the publish builder — no title text hardcoded in the template. The recurring market-scan cron edits that line when the titles evolve, which republishes the report.

#### Scenario: Titles update from the source, no template edit
- **WHEN** the scan-criteria line in §8 changes and publish re-runs
- **THEN** the served report reflects the new titles (and the section still has no hardcoded title text — the raw template contains no role-title string)