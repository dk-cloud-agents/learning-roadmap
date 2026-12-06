# Test Results — media-card-sources-tags

Executed: **05.12.26** — fixture tests against `build_learning_media()` (scratch, synthetic ledger), then the LIVE publish + served-page verification. Real evidence from the served page: https://dk-cloud-agents.github.io/learning-roadmap/

| # | Test case | Result | Evidence |
|---|-----------|--------|----------|
| T1 | Single-tag item renders | **PASS** | Fixture: `class="tag">Inception</span>` emitted; live page shows 2 `Inception` chips (Deep Work, AI Roadmap rows) |
| T2 | Multi-tag item renders all | **PASS** | UX-continuity row (`Build, Test, Ship/Maintain`) renders 3 chips — live page contains `Test` and `Ship/Maintain` chips (grep: Test ×1, Ship/Maintain ×1, Build ×4) |
| T3 | Untagged item renders cleanly | **PASS** | Fixture row with empty Tags cell → no chip, no error; live chip count (8) equals exactly the 6 rows' tags (no stray chips) |
| T4 | Why-line rendered | **PASS** | Live page: 6 `class="why"` spans (one per counted item) |
| T5 | Empty why-cell renders cleanly | **PASS** | Fixture: no `<span class="why"></span>` emitted; item renders title + badge only |
| T6 | URL hygiene regression | **PASS** | Fixture + live: href is exactly `https://www.nngroup.com/articles/design-systems-vs-style-guides/` — no `);` / `%3B` leak |
| T7 | Portfolio metric unchanged | **PASS** | Found + fixed a real regression: `media_count()` counted literal `<li>` which the new `<li class="media-item">` no longer matches (20 → 14). Fixed to count `class="media-item"`; final metric **20** = 14 levers + 6 media — identical to pre-change |
| T8 | Backfill allocation visible | **PASS** | Live chips match the approved allocation exactly: Build ×4 (Hermes, Paperclip, Better Stack, UX research), Inception ×2 (Deep Work, AI Roadmap), Test ×1 + Ship/Maintain ×1 (UX research) |
| T9 | Live publish + other cards intact | **PASS** | Publish exited 0, commit + push verified; `_check_sections` passed (all section markers present); Certifications/Courses/Applied cards and the report's other sections unchanged |

**Regression found by the plan itself:** T7 caught that the metric silently dropped when the item markup changed — exactly the class of silent regression the metric-unchanged case exists for. Fixed and re-verified.

**UX acceptance:** pending D K's look at the live card (chips + why-lines under each item).
