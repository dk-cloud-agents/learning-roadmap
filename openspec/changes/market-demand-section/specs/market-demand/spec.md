# market-demand Specification

## ADDED Requirements

### Requirement: Data-driven "Cutting edge" section
The learning roadmap SHALL render a **"Cutting edge"** section whose content is generated from a markdown source by the publish script — the template holds only an empty `<!--SECTION:market_demand-->` container and styling; **no skill text is hardcoded in the template**.

#### Scenario: The report shows the Cutting edge section
- **WHEN** the roadmap publishes
- **THEN** a section titled with the **"Cutting edge &#8212; the skills the market is moving toward"** wording appears between Learning Portfolio and Next steps, listing the configured in-demand skills as expandable cards

#### Scenario: Data comes from the markdown source, not the front end
- **WHEN** the section renders
- **THEN** every skill name, market percentage, status dot, and "building" step is read from the markdown source by the publish builder; the generated HTML contains no hardcoded skill text (grep the served page for a skill name that originates in the source and is absent from the template)

### Requirement: Expandable, mobile-friendly skill cards
Each in-demand skill SHALL be a native `<details>/<summary>` vertical card: skill name + status dot + the % of postings that asked for it, expanding (tap, mobile-first) to a single concrete **Building:** step. No library may be required.

#### Scenario: Collapsed by default, expands on tap
- **WHEN** the section loads
- **THEN** each card shows skill + % collapsed; tapping the card header expands it to reveal the Building: step; tapping again collapses it (native `<details>` behavior)
- **AND** on a mobile viewport (~390px) scrolling is vertical with no horizontal overflow (`scrollWidth == innerWidth`)

### Requirement: Design continuity
The section SHALL use the report's Hung design tokens (`DESIGN_GUIDE.md`): light theme, white cards with the standard border/radius, `#1f2421` text, muted (`#8a8f8a`) labels/percentages, status dots that never distort (a flex child dot is a fixed `14×14` circle via `min-width` + `flex-shrink:0`).

#### Scenario: Round status dots stay circular
- **WHEN** a card renders
- **THEN** the status dot is a perfect circle (width == height == 14px), not squeezed into an ellipse

### Requirement: Wording and refresh framing
The section SHALL use the **"Cutting edge"** tagline and a footer noting the recurring market re-scan; it SHALL NOT use "hire-ready", "goal line", or an "in hand" claim for unfinished skills.

#### Scenario: No hire-ready / goal-line framing
- **WHEN** the section renders
- **THEN** the served page does not contain the strings "hire-ready" or "HIRE-READY" (grep)
- **AND** the footer conveys the recurring nature, e.g. "building to stay ahead of what the market asks &#183; re-checked every 4 weeks"

### Requirement: Refreshable on a recurring cadence
The data source SHALL support updating the market numbers without editing the template (edit the markdown source, re-run the publish script = section updates), so the ~4-week market re-scan flows straight into the report.

#### Scenario: Changing a source value republishes
- **WHEN** a skill row's percentage or Building step is edited in the markdown source and `publish_learning_roadmap.py` re-runs
- **THEN** the served page reflects the new value (no template edit required)