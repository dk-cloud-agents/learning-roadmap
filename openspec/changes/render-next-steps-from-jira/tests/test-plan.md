# Test Plan — render-next-steps-from-jira

Approved by D K 2026-11-21 (plan + test-plan gate). Results filled in real in `results.md`. No fabricated passes.

| # | Case | Input / method | Expected outcome |
|---|------|----------------|------------------|
| 1 | Happy path | Real Jira query `project=SCRUM AND status NOT IN (Done, Closed) ORDER BY Rank ASC` | Returns top-3 not-done (SCRUM-5, 6, 3); done items excluded by the JQL |
| 2 | Done excluded | Verify real JQL result | No Done/Closed issue in the returned set |
| 3 | Render | `build_next_steps_from_jira` on the real top-3 | Exactly 3 `<li>`; each has title + `[SCRUM-N]` + browse link; no error marker |
| 4 | API failure | Force `fetch_jira_top3` to return an error | Render shows a visible "⚠ Could not reach Jira" note; publish exits 0 |
| 5 | Empty backlog | Stub empty issues list | Render shows "Nothing next — backlog cleared 🎉" placeholder |
| 6 | Live E2E | Publish; load live URL | Next steps shows the real Jira top-3 with links; old §4 text gone |
| 7 | Regression | Live page + publish runs | Other sections + "18 portfolio items" metric intact; silent when unchanged; scoped `index.html` commit; mobile no-overflow |