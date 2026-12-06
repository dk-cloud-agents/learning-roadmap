# learning-media Delta Specification

## Modified Requirements

### Requirement: Lifecycle-stage tags on learning items
Each counted learning-media item SHALL carry one or more lifecycle-stage tags from a **fixed vocabulary**: `Inception`, `Build`, `Test`, `Ship/Maintain`. Tags SHALL be stored as a `Tags` column in the ledger markdown, comma-separated for multiple tags. The report SHALL render the tags as small chips on the item in the Learning media card. Tags are metadata: they SHALL NOT affect the portfolio-items headline metric. An item MAY have no tags (renders without chips).

#### Scenario: Single-tag item
- **WHEN** a counted item has one tag (e.g. `Tags: Inception`)
- **THEN** the Learning media card renders the item with a single chip labelled `Inception`

#### Scenario: Multi-tag item
- **WHEN** a counted item has multiple tags (e.g. `Tags: Build, Test`)
- **THEN** the card renders ALL tags as separate chips on that item (no truncation to the first)

#### Scenario: Untagged item
- **WHEN** a counted item has an empty Tags cell
- **THEN** the item renders normally with no chips, and the publish does not fail

#### Scenario: Proposed backfill allocation
- **WHEN** the ledger is first migrated to the Tags column
- **THEN** existing counted items are allocated as follows (proposed; D K confirms or adjusts): Deep Work is Over → `Inception`; Hermes Beginner's Guide → `Build`; AI Roadmap You Actually Need → `Inception`; Paperclip → `Build`; AI agents copied Word/Excel/PPT → `Build`; UX design continuity research → `Build, Test, Ship/Maintain`

### Requirement: Why-it-counted line on the card
The Learning media card SHALL render the ledger's **"Why it counted"** text for each counted item as a muted line under the title, so the source trail and vault-note pointers are visible in the report, not only in the ledger.

#### Scenario: Why-line rendered
- **WHEN** a counted item has a non-empty Why-it-counted cell
- **THEN** the card renders that text as a muted second line beneath the item's title

#### Scenario: Empty why-cell
- **WHEN** a counted item has an empty Why cell
- **THEN** the item renders with title + tags only; no dangling empty line
