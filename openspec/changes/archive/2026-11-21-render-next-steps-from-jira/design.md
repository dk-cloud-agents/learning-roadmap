# Design

## Context

See `proposal.md` — Why. The publish script currently renders Next steps from `learning_roadmap.md` §4 via `build_next_steps()`. We replace that with a live Jira fetch. Credentials (`JIRA_EMAIL`, `JIRA_API_TOKEN`) are already stored in `/opt/data/.env`; Jira REST access is verified working (Auth Basic, endpoint `/rest/api/3/search/jql` — note the old `/search` returns 410).

## Goals / Non-Goals

**Goals:**
- Next steps = top 3 not-done issues from Jira SCRUM backlog, Rank-ordered, with ticket IDs + links.
- Credentials stay private in `.env`; never in the script or report.
- Live: re-grooming Jira re-flow the report on next publish.
- Fall back gracefully on API failure.

**Non-Goals:**
- No change to other report sections, portfolio, or the roadmap file beyond §4 becoming archive/pointer.
- No new external dependencies beyond Python stdlib (urllib) + the stored token.

## Decisions

**D1 — Standard library HTTP, not a new client lib.** Use `urllib.request` with Basic auth (base64 `email:token`). Rationale: zero new deps; the script already uses stdlib; matches the verified probe code. Alternative (requests) rejected — no benefit for one GET.

**D2 — Query + top-3 selection.** JQL: `project=SCRUM AND status NOT IN (Done, Closed) ORDER BY Rank ASC`, `maxResults=5`, take `[:3]`. Rationale: Rank is the backlog drag order (D K's grooming); done items excluded by status. We fetch a small buffer (5) in case of paging edge cases, then slice 3.

**D3 — Render format.** Each item: `<li><a href="https://dk-projects.atlassian.net/browse/<KEY>">Summary</a> <span class="tag">SCRUM-N</span></li>` — title links to the ticket, ID shown beside it. Keeps it scannable and public-friendly. The old "Open gate" badge notion is Dropped unless D K wants it back (gate info lives on the Jira ticket now).

**D4 — Failure handling (fail loudly, never stale).** If the Jira call throws or returns non-200, the publish script alerts and **prints a clear error into the Next steps section** ("⚠ Could not reach Jira backlog") rather than silently reusing stale §4 content or rendering empty. This honours the spec's "never silently stale" rule. Runner listed: a non-fatal alert + degraded section, publish still exits 0 (so cron isn't wedged) but with the visible error so D K notices.

**D5 — Read credentials from `.env` at runtime.** Load `JIRA_EMAIL`/`JIRA_API_TOKEN` from `/opt/data/.env` in the script (small parser or `python-dotenv`-free manual read). If missing, treat as API failure path. Never hardcode.

**D6 — §4 becomes archive/pointer.** `learning_roadmap.md` §4 keeps its note ("source = Jira") but no longer feeds the renderer; `build_next_steps` reads from Jira instead.

## Risks / Trade-offs

- **Jira API drift** (endpoints move — as the `/search`→`/search/jql` 410 proved) → isolate the API call in one function + the API-failure path renders a visible error; a fixture test asserts the failure branch.
- **Credentials exposure** → read from `.env` only; the renderer never echoes the token; `.env` perms already `-rw-------`.
- **Rate limits** → one GET per publish, far under Free tier burst (100/s) and hourly quota; no risk.
- **Empty backlog** → if no non-done issues, render a quiet "Nothing next — backlog cleared 🎉" placeholder rather than empty.

## Migration Plan

1. Add Jira fetch + `build_next_steps_from_jira()`; keep `build_next_steps` as fallback path reference.
2. Fixture: stub Jira response → assert top-3 render; force API error → assert visible error note.
3. Publish real report; verify Next steps on live URL shows SCRUM-5/6/3 with links.
4. Archive change (sync `jira-backlog-source` delta into main specs).

## Open Questions

- Keep or drop the "Open gate" badge for non-done items? (Design default: drop — gate context lives on the ticket; revisit if D K wants it surfaced.)
- Rank order vs priority: current default is Rank; if D K prefers the `priority` field, it's a one-line JQL change.