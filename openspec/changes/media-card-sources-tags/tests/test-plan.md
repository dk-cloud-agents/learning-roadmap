# Test Plan — media-card-sources-tags (approval-gated)

| # | Test case | Input | Expected outcome | Status |
|---|-----------|-------|------------------|--------|
| T1 | Single-tag item renders | Fixture ledger row with `Tags: Inception` | Card shows the item with one chip labelled `Inception`; no extra chips | pending |
| T2 | Multi-tag item renders all | Fixture row with `Tags: Build, Test` | Card shows BOTH chips `Build` and `Test` on the item | pending |
| T3 | Untagged item renders cleanly | Fixture row with empty Tags cell | Item renders with title + medium badge, NO chip, no error | pending |
| T4 | Why-line rendered | Fixture row with a non-empty Why-it-counted cell | Card shows the why text as a muted line under the title | pending |
| T5 | Empty why-cell renders cleanly | Fixture row with empty Why cell | Item renders with no dangling empty line | pending |
| T6 | URL hygiene regression | The 05.12.26 research row (Source with one clean URL) | Title links to exactly `https://www.nngroup.com/articles/design-systems-vs-style-guides/` (no `);` / `%3B` leak) | pending |
| T7 | Portfolio metric unchanged | Ledger with tags + why-lines, before/after publish | Headline portfolio-items count identical before and after the change | pending |
| T8 | Backfill allocation visible | Real ledger after backfill (6 rows) | All 6 rows show their proposed chips on the served page; D K confirms the allocation | pending |
| T9 | Live publish + other cards intact | Real publish run | Learning media card shows chips + why-lines; Certifications/Courses/Applied cards and the report's other sections unchanged | pending |

Notes: all rows run against a fixture scratch build first, then the live publish; real evidence (served-page grep / screenshot) recorded in `results.md` after implementation.
