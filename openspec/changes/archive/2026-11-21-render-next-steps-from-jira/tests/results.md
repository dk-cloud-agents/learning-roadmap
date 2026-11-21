# Test Results — render-next-steps-from-jira

Filled with REAL results after execution, 2026-11-21. No fabricated passes.

| # | Case | Status | Evidence |
|---|------|--------|----------|
| 1 | Happy path | **pass** | `test_jira.py` live fetch: `fetch_jira_top3()` returned `[(SCRUM-5, To Do, cos Sprint 1 — approval), (SCRUM-6, To Do, Agentic AI course), (SCRUM-3, In Progress, Task 3)]`, err=None |
| 2 | Done excluded | **pass** | Same run: keys = [SCRUM-5, SCRUM-6, SCRUM-3]; Done SCRUM-1/SCRUM-2 not in result (excluded by the JQL `status NOT IN (Done, Closed)`) |
| 3 | Render | **pass** | `build_next_steps_from_jira` → exactly 3 `<li>`; each `…/browse/SCRUM-N` link + `[SCRUM-N]` suffix; no `⚠` |
| 4 | API failure | **pass** | Monkeypatched `fetch_jira_top3` → `(None, "Could not reach Jira: ConnectionRefused")` → render `<li class="hint">⚠ Could not reach Jira…`; publish path exits 0 (no stale §4) |
| 5 | Empty backlog | **pass** | Stubbed `([], None)` → render = "Nothing next — backlog cleared 🎉" placeholder |
| 6 | Live E2E | **pass** | Live URL (browser DOM, cache-busted): Next steps = "cos Sprint 1 — approval [SCRUM-5] · Agentic AI course — continue learning [SCRUM-6] · Task 3 [SCRUM-3]", each linked; old §4 text ("Approve cos Sprint 1 (onboarding…") absent |
| 7 | Regression | **pass** | Live metric "18 portfolio items" intact; lifecycle/portfolio/learning-media render; publish re-run silent (exit 0, no commit); report commit `14002ef` scoped to `index.html` only; 390px no horizontal overflow |

All 7 cases executed with real tool output on 2026-11-21 (live Jira API + fixture stubs + live browser DOM + git evidence). No fabricated results.