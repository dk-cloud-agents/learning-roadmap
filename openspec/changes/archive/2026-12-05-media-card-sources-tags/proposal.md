# Proposal

## Why

Two gaps surfaced while anchoring the UX-design-continuity research in Lars' report:

1. **Research trace is invisible on the report.** The Learning media card renders only date + linked title + medium badge; the "Why it counted" column (which carries the vault-note pointer and the source trail) is never emitted. D K asked that the sources that led to a recommendation be visible *in the report*, not only in the second brain.

2. **Learning is not organized by lifecycle stage.** D K wants each media/learning item allocated to the capability-map categories she already uses — **Inception · Build · Test · Ship/Maintain** — so she can see at a glance which part of the product lifecycle each piece of learning addresses. One item can address several categories.

## What Changes

- The Learning media card renders the **"Why it counted" line** (muted, under the title) for each item — carrying the source trail / vault-note pointer that lives in the ledger.
- The `learning_media.md` ledger gains a **`Tags` column**; each counted item carries one or more lifecycle-stage tags from a fixed vocabulary (**Inception · Build · Test · Ship/Maintain**), multi-tag allowed (comma-separated).
- The card renders the tags as small **chips** on each item; untagged items render without chips (no crash, no empty chip).
- Existing counted items get a **proposed backfill allocation** (listed in the spec) for D K to confirm or adjust.

## Capabilities

### Modified Capabilities
- `learning-media`: the card gains a why-line and lifecycle-stage tags per item; the ledger gains a Tags column with a fixed multi-allowed vocabulary.

## Impact

- `/opt/data/learning_media.md` — new `Tags` column + backfilled allocations.
- `/opt/data/scripts/publish_learning_roadmap.py` — `build_learning_media()` parses the Tags column and the why-column, emits chips + why-line.
- `/opt/data/learning_roadmap_diagram.html` — small chip styling (reusing the existing badge design language; no redesign).
- Portfolio-items metric unchanged by tags (tags are metadata, not count).
