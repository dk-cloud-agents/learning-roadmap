# Tasks

## 1. Ledger schema + backfill

- [ ] 1.1 Add the `Tags` column header to the `## Consumed & counted` table in `/opt/data/learning_media.md` (`Date | Title | Medium | Source / Link | Why it counted | Tags`).
- [ ] 1.2 Backfill the 6 existing counted rows with the proposed allocations from the spec (Inception / Build / Test / Ship-Maintain); present the allocation to D K for confirmation before finalizing.

## 2. Builder (`publish_learning_roadmap.py`)

- [ ] 2.1 In `build_learning_media()`: parse the 6th cell as tags (split on `,`, strip, dedupe, filter empties); emit a `.tag` chip per tag; render the Why-it-counted cell as a `.why` line under the title (skip when empty).
- [ ] 2.2 Keep the URL-linkify regex fix (`https?://[^\s;)]+`) intact; ensure chips/why-line don't alter `media_count()` or other portfolio cards.
- [ ] 2.3 Fixture-test the builder in a scratch script (single-tag / multi-tag / untagged / empty-why rows) — assert emitted HTML before touching the real ledger.

## 3. Template styling

- [ ] 3.1 Add minimal `.why` and `.tag` CSS to `learning_roadmap_diagram.html` using the existing light-theme badge tokens (no redesign, no new palette).

## 4. Tests + validate

- [ ] 4.1 `tests/test-plan.md` exists with all rows pending (approval-gated before implementation). After implementation, fill `tests/results.md` with real outcomes/evidence; run `openspec validate --changes media-card-sources-tags` until clean.

## 5. Ship

- [ ] 5.1 Run the publish script; verify the served page shows the why-line + chips (single, multi, untagged rows) and that the portfolio metric is unchanged; commit spec + results; on D K's acceptance archive the change.
