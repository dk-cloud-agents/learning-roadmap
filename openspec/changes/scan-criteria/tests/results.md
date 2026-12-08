# Test Results — scan-criteria

Executed **08.12.26** — publish + repo-raw + headless DOM probe. Real evidence.

| # | Test case | Result | Evidence |
|---|-----------|--------|----------|
| T1 | Info icon renders | **PASS** | Served `index.html` contains `&#8505;` (ℹ️) in a `.scan-info` `<details>` beside the Cutting edge heading |
| T2 | Data-driven titles | **PASS** | Served page shows "AI Product Owner; Product Manager AI; Agentic AI Product Owner; …" (from §8); `grep -c "AI Product Owner" learning_roadmap_diagram.html` = **0** (no title text in the template) |
| T3 | Collapsed by default + expands | **PASS** | Headless probe: `icon=present, open-before=false, open-after=true, titles=true` — collapsed by default, tapping ℹ️ opens the dropdown revealing the scan criteria |
| T4 | Refresh from source | Mechanism PASS (cron follow-on) | `build_scan_info()` is read-from-source (no template edit); the recurring scan (separate deliverable) drives the §8 line. Interplay verified by the data-driven fixture pattern |