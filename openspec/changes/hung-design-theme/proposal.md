# Proposal

## Why

Lars' report (the learning roadmap) had a bespoke light "Notion-style" design (navy band header, warm cards). D K asked whether Hung's report design system — documented in `DESIGN_GUIDE.md` — could be applied to it, for a consistent visual identity across her two coach reports. A restyle mockup (layout + content unchanged, tokens swapped) was shown and **approved (06.12.26)**.

## What Changes

- The learning roadmap's **visual styling** is re-tokenized to Hung's report design (`DESIGN_GUIDE.md`): green status header + white text + real avatar (Hung's fixed-collapsible header pattern), one white content card with 24px rounded top, `#1f2421` text/accent, uppercase micro-labels, system font stack, binary status colors (strong = green, early = red, in-progress = muted), chips/tags and numbered next-steps in the new palette.
- **Layout, section order, and content are 100% unchanged** — this is a theme swap only (the `<style>` token layer), not a redesign.

## Capabilities

### New Capabilities
- `roadmap-hung-theme`: the learning roadmap's visual theme follows Hung's Report design tokens (per `DESIGN_GUIDE.md`) while preserving its structure, content, and responsive behavior.

## Impact

- `/opt/data/learning_roadmap_diagram.html` — the `<style>` block is replaced with the Hung-token stylesheet (same one reviewed in the approved mockup). No data markers, section markers, JS, or body structure change.
- Publish pipeline unchanged (reads the repo template → generates `index.html`).
- `DESIGN_GUIDE.md` — unchanged (it is the source; no new tokens).