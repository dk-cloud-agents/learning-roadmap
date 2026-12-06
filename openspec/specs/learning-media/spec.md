# learning-media Specification

## Purpose

The learning-media ledger is a medium-independent record of learning content D K has consumed and chosen to count — YouTube videos, research papers, blogs, conversations, lectures, TV programs and more — where a piece counts only when she logs it and asks the agent to remember it. The report renders it as a data-driven card within the Learning Portfolio.

## Requirements

### Requirement: Medium-independent learning-media ledger
The report SHALL present learning media as a **card within the Learning Portfolio grid** alongside Certifications, Courses, and Applied learning — each item carrying a `medium` metadata value (video / paper / blog / conversation / lecture / TV / other) rather than the category being the format. Content SHALL count only when D K logs it and asks the agent to remember it (passive consumption does not count), and a counted item SHALL be included in the portfolio-items headline metric.

#### Scenario: Logged item appears in the portfolio card
- **WHEN** D K logs a consumed learning item (e.g. a YouTube video) with date and source into the ledger markdown and the publish script runs
- **THEN** the Learning media card inside the Learning Portfolio renders that item with its date, title, medium, and source; and it is counted in the headline portfolio-items metric

#### Scenario: Medium-independence
- **WHEN** D K logs items of different media types (video, research paper, blog, conversation, lecture, TV)
- **THEN** all appear in the same Learning media card regardless of medium, ordered/grouped only by date or medium metadata, never by format-specific subsections

#### Scenario: Parked items are not counted
- **WHEN** an item is saved for review but not yet consumed (parked/inbox)
- **THEN** it does not appear as counted progress and is excluded from the portfolio-items metric; it is kept separate and flagged as not-yet-counted

### Requirement: Data-driven rendering
The Learning media card SHALL be generated from its source-of-truth markdown by the publish script — never hand-edited HTML — and SHALL render inside the Learning Portfolio grid, matching the fully data-driven report pattern.

#### Scenario: Ledger edit updates the card
- **WHEN** the ledger markdown changes and the publish script runs
- **THEN** the Learning media card reflects the change without any manual template edit

#### Scenario: Empty ledger renders cleanly
- **WHEN** the ledger has no counted items
- **THEN** the card renders an empty-state (e.g. a quiet placeholder) and contributes 0 to the portfolio-items metric, rather than failing or showing stale content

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