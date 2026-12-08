# scan-criteria Specification

## ADDED Requirements

### Requirement: Info icon reveals scan criteria
The "Cutting edge" section SHALL carry a small info icon beside its heading that, when tapped, reveals a compact note: the **role titles** the market scan searches under. The note SHALL stay collapsed by default so the section headline stays clutter-free.

#### Scenario: The info icon shows the tracked role titles
- **WHEN** the roadmap publishes
- **THEN** an info icon appears next to the "Cutting edge" heading; tapping it reveals the current **scan criteria — role titles** (data-driven), collapsed by default (`details.open === false` until tapped)

### Requirement: Recurring market-scan job
The market scan SHALL run on a recurring schedule (**every ~4 weeks**) as a scheduled job. Each run performs **two steps**:
1. **Role-title validation** — check that the current scan-criteria role titles (in `learning_roadmap.md` §8) still reflect how the market names AI/agentic PO and forward-deployed AI-engineer roles in Germany/EU. If a title no longer surfaces relevant postings, or a new title has replaced it, **adopt the updated titles** and record the change (the report's info icon shows the new titles after republish).
2. **Fresh 20-ad re-rank** — gather ~20 new postings (at least 10 PO/PM), extract their requirement texts, **re-tally the fixed skill vocabulary per role group**, and update the **Google Sheet** (append a new block to `Trend`, refresh `Skills ranked` and `Role matrix`) and the report's `Cutting edge` source.

#### Scenario: The scan runs its two steps on schedule
- **WHEN** the scheduled job fires on its ~4-week cadence
- **THEN** it validates the role titles, gathers and extracts fresh postings, re-ranks the skills, and updates the sheet + §8 + report

#### Scenario: Role titles evolve
- **WHEN** the scan finds a role title has changed in the market
- **THEN** it adopts the new title, updates the §8 scan-criteria line, and the info icon renders the new titles after republish

### Requirement: Deterministic updater
The re-rank SHALL be computed by a deterministic updater that consumes an extraction JSON, re-tallies the fixed 19-skill vocabulary, and writes back:
- **preserves D K's "building step" text** for skills she already tracks (only the market percentages update),
- **surfaces a new top-3 skill** not yet tracked by adding it with a **"define the building step"** placeholder (so she decides what to build),
- writes the refreshed skill rows + scan-criteria titles into `learning_roadmap.md` §8,
- **republishes the report** so the served page reflects the new snapshot.

#### Scenario: A scan preserves tracked skills, surfaces new ones
- **WHEN** the updater runs on a fresh extraction
- **THEN** a tracked skill's market % changes but its "building step" text is unchanged; a skill newly in the top-3 but not tracked is added with a define-placeholder

#### Scenario: The refresh reaches the served report
- **WHEN** a scan completes and the publish script re-runs
- **THEN** the served page reflects the new snapshot for both the Cutting-edge skill list and the scan-criteria role titles, with no template edit

### Requirement: Data-driven; no front-end hardcoding
All scan output (role titles, skill percentages, building steps) SHALL be data-driven from `learning_roadmap.md` §8 via the publish builder — the template holds only marker containers and styling; a scan or a source edit updates the report, not the template.

#### Scenario: Titles/skills are not hardcoded
- **WHEN** the roadmap publishes
- **THEN** the raw template contains none of the role-title or skill strings (they ride only in the rendered-from-source output)