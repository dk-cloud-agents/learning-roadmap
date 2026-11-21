# Tasks

## Locked plan gate (D K approves this change's plan + test plan before implementation)

- [x] D K reviews the change artifacts (proposal, spec, design, task list + test plan)
- [x] D K approves — nothing below runs before approval
- [x] After approval: implement, run tests, fill real results, present for acceptance, then archive

## 1. Credentials loader

- [x] 1.1 Add a small `.env` reader (no new dep) that loads `JIRA_EMAIL` + `JIRA_API_TOKEN` from `/opt/data/.env`
- [x] 1.2 If either is missing, treat as API-failure path (visible error in section), never hardcode credentials

## 2. Jira fetch + builder

- [x] 2.1 Add `fetch_jira_top3()` — HTTP GET `/rest/api/3/search/jql` with Basic auth, JQL `project=SCRUM AND status NOT IN (Done, Closed) ORDER BY Rank ASC`, `maxResults=5`, return first 3 issues (key, status, summary)
- [x] 2.2 Add `build_next_steps_from_jira(issues)` — render `<li><a href="…/browse/<KEY>">summary</a> <span class="tag">KEY</span></li>` for each
- [x] 2.3 Wire into `BUILDERS`/`SECTIONS` replacing the §4-based `build_next_steps` (or branch to it on API success, fallback otherwise)
- [x] 2.4 Empty backlog → render a quiet "Nothing next" placeholder

## 3. Failure handling

- [x] 3.1 On Jira API error (HTTP != 200, network, missing creds): render a clear error note in the section, alert, and exit 0 — never render stale §4 content or a bare empty
- [x] 3.2 Isolate the API call in one function so the failure branch is fixture-testable

## 4. Insurance / regression

- [x] 4.1 Confirm `ORDER BY Rank ASC` is supported by the current Jira API (verified in proposal: works, returns SCRUM-5/6/3)

## 5. Tests (on D K's approved test plan — real results)

- [x] 5.1 Fixture — happy path: stub a Jira response with 3 not-done issues → assert render includes each summary + key + browse link
- [x] 5.2 Fixture — done excluded: stub with done + not-done issues → assert only top-3 not-done render
- [x] 5.3 Fixture — API failure: force a non-200 → assert the visible error note appears, publish exits 0
- [x] 5.4 Live E2E: publish → verify Next steps on the live URL shows the real Jira top-3 (SCRUM-5, 6, 3) with links
- [x] 5.5 Regression: other sections + portfolio metric intact; publish silent when unchanged; scoped `index.html` commit; mobile no-overflow

## 6. Deliverables

- [x] 6.1 Fill `test-plan.md` + `results.md` (real pass/fail + evidence)
- [x] 6.2 Hand D K the live link + test report for acceptance

## Workflow follow-up (after acceptance)

- `openspec archive` the change (+ sync `jira-backlog-source` delta into main specs)
- Update `learning_roadmap.md` §4 note to reflect it's fully superseded
- Add the Jira-query pattern to the `jira` skill as a reference