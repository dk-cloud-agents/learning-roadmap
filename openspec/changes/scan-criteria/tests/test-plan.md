# Test Plan — scan-criteria (reworked; includes the recurring scan)

> Status: all **pending** — D K rejected the pre-spec implementation (08.12.26). These run against the reworked spec; real evidence only, no fabricated passes.

| # | Test case | Inputs / method | Expected outcome | Status |
|---|-----------|-----------------|------------------|--------|
| T1 | Info icon renders + data-driven | Publish; grep served page + raw template | ℹ️ (`&#8505;`) beside the Cutting edge heading; served page shows the §8 role titles; raw template contains none (grep = 0) | pending |
| T2 | Info icon collapsed by default, expands | Headless probe | `.scan-info details.open === false` initially; click → open reveals the scan-criteria titles | pending |
| T3 | Deterministic updater: tally + sheet | Run `market_scan.py` on a known extraction JSON | The 19-skill tally matches by-hand counts for a small fixture; sheet `Skills ranked` rewritten + a `Trend` block appended + `Role matrix` rewritten with the fixture ads | pending |
| T4 | Updater preserves building steps, surfaces new top-3 | Fixture extraction whose top-3 includes a not-yet-tracked skill | Tracked skills' % change but their building-step text is unchanged; the untracked top-3 skill is added to §8 with a "define the building step" placeholder | pending |
| T5 | Role-title validation | Recorded decision exercise | Given current titles + market signal that a title evolved, the scan adopts the new title and rewrites the §8 scan-criteria line | pending (judgment; record reasoning) |
| T6 | Refresh reaches the served report | After updater + `publish_learning_roadmap.py` | Served page reflects the new snapshot for both the Cutting-edge skills and the scan-criteria titles; no template edit | pending |
| T7 | Recurring job registered + schedule | `hermes cron list` | A "Market scan" job exists with a ~4-week cadence and a next-run date | pending |
| T8 | Publish / spec hygiene | Publish script + `openspec validate --changes scan-criteria` | Publish exits 0; validate clean | pending |

**Honest non-testables (recorded as N-A, never faked):** the live web-gathering of 20 ads and the actual future firing of the schedule depend on the environment/time — verified by the job registration (T7) + a real snapshot run (T3–T6), not by waiting for the next firing.