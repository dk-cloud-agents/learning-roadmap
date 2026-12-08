# Proposal

## Why

D K wants her learning roadmap to show **current market demand** and keep her skills **cutting-edge** — not a static list, but the top skills employers are asking for right now, and what she is **building** to keep pace with demand. The approved concept (and mockup `mockups/roadmap_full_mockup.html`, tagline **"Cutting edge"**) is a **vertical, expandable roadmap**: for each in-demand skill, a card shows how often the market asked for it and unfolds (mobile-tap) to the concrete "building" step. Demand is re-scanned every 4 weeks so the section stays a living market pulse. Explicitly **not** a "hire-ready / get-hired" framing.

## What Changes

- The learning roadmap report gains one new **"Cutting edge"** section (between Learning Portfolio and Next steps), replacing the prior conceptual mockups (the dense card version and the "hire-ready" wording are both superseded).
- Each item is a native `<details>/<summary>` card: skill name + status dot + % of postings that asked + an expandable "Building:" step. Native details = no library, mobile-fit, zero-dependency (research verdict: accordion/tree libs exist but native `<details>` is the best fit for this static, data-driven report).
- **Data-driven**: the cards are rendered by `publish_learning_roadmap.py` from a markdown source, so no skill text is hardcoded in the template (front end carries only the section marker + styling).
- Wording locked: **"Cutting edge"** tagline; **no** "hire-ready / goal line / in hand" phrasing.

## Capabilities

### New capabilities
- `market-demand`: the learning roadmap report shows a data-driven "Cutting edge" section — an expandable vertical list of the top skills employers are asking for, each with market frequency and the D K's concrete "building" step to stay ahead, re-scannable on demand.

## Impact

- Source of truth: a new `## Market demand` section in `learning_roadmap.md` (or a dedicated `learning_market_demand.md`), one row per skill.
- `publish_learning_roadmap.py`: add a builder + `<!--SECTION:market_demand-->` emission (following the existing builder contract — inbound source constants, lambda signatures, builders registry).
- Template `learning_roadmap_diagram.html`: add the empty `<!--SECTION:market_demand-->` container + the details-card styling (incl. the `flex-shrink:0` dot fix). No body/data changes elsewhere.
- Design tokens: Hung design system (`DESIGN_GUIDE.md`) — light theme, white cards, `#1f2421` text, muted labels, green/muted status dots.