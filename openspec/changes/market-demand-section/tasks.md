# Tasks

## 1. Data source
- [ ] 1.1 Add `## Market demand` to `learning_roadmap.md` with the 3 current skills (Agentic, LLM, AI evaluation & quality) + the scan date.

## 2. Builder + template
- [ ] 2.1 `publish_learning_roadmap.py`: add `MARKET_MD` source, `build_market_demand()`, register in `BUILDERS`, extend builder signatures + `build_data`/`main` reads.
- [ ] 2.2 Template: add the `<!--SECTION:market_demand-->` section block (Cutting edge label + footer) plus the details-card CSS incl. the `flex-shrink:0` dot fix.

## 3. Verify
- [ ] 3.1 Fixture-test the builder (edit source row in-memory → build → section changed → restore).
- [ ] 3.2 Publish; grep served page for the new section, a source value, and the absence of "hire-ready".
- [ ] 3.3 Headless mobile probe (~390px): no horizontal overflow; details tap-expands.

## 4. Tests + validate
- [ ] 4.1 `tests/test-plan.md` present; execute and fill real results; `openspec validate --changes market-demand-section` clean.

## 5. Ship
- [ ] 5.1 Commit + push; present live result + test report; on acceptance archive the change and link it from SCRUM-12.