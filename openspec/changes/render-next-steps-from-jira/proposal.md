# Proposal

## Why

D K chose **Jira (`dk-projects`, SCRUM)** as the single source of truth for her learning backlog (decision 21.11.26), replacing `learning_roadmap.md` §4 as the driver of the report's "Next steps" section. Today the report still renders §4 text; it must instead render the **live Jira backlog** so the report stays true to the board she grooms. D K wants the section to show the **top three not-done items** (defined by backlog Rank order).

## What Changes

- Replace the `learning_roadmap.md` §4 → Next steps rendering with a **Jira query**.
- Query: `project=SCRUM AND status NOT IN (Done, Closed) ORDER BY Rank ASC`, take the first 3.
- Render each item as **title + ticket ID** (e.g. "cos Sprint 1 — approval [SCRUM-5]"), linkable to `https://dk-projects.atlassian.net/browse/<KEY>`.
- The publish script reads Jira via its REST API (`/rest/api/3/search/jql`) using the stored `JIRA_EMAIL` + `JIRA_API_TOKEN` from `/opt/data/.env`.
- `learning_roadmap.md` §4 remains as a human archive/pointer but no longer feeds the report section.
- Non-breaking: other report sections (portfolio, lifecycle, agentic core, learning media) unchanged.

## Capabilities

### New Capabilities
- `jira-backlog-source`: the Jira cloud backlog as the report's Next-steps data source — reads live issues (not-done, Rank-ordered, top N) and renders them with IDs/links.

### Modified Capabilities
*(none — new capability; the Next-steps requirement is superseded by this surface on publish)*

## Impact

- `publish_learning_roadmap.py` — add a Jira fetch step (HTTP GET, Basic auth from `.env`) + a `build_next_steps_from_jira()` that queries and renders top-3.
- New Jira REST integration; on API failure the publish should fail loudly or fall back gracefully (see design).
- No change to `.env` (credentials already stored).
- Generated `index.html` — output only.
- `learning_roadmap.md` §4 — becomes archive/pointer (already updated on 21.11.26).