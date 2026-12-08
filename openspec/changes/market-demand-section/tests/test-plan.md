# Test Plan — market-demand-section

| # | Test case | Input | Expected outcome | Status |
|---|-----------|-------|------------------|--------|
| T1 | Cutting edge section renders | Publish the roadmap | Served page contains the "Cutting edge" section between Learning Portfolio and Next steps with the configured skill cards | pending |
| T2 | Data-driven (no front-end hardcoding) | Inspect template + served page | `<!--SECTION:market_demand-->` present; changing a source row in the markdown and re-publishing updates the served value; a skill string is absent from the raw template | pending |
| T3 | Expandable cards, mobile | Headless mobile viewport (~390px) | Each card collapsed by default (skill + %); tapping expands to the Building: step and re-collapses; vertical scroll, `scrollWidth == innerWidth` (no horizontal overflow) | pending |
| T4 | Round status dots | Render a card | Status dot is a perfect 14×14 circle (pixel check), not an ellipse | pending |
| T5 | Wording | Grep served page | Contains "Cutting edge … the skills the market is moving toward"; does NOT contain "hire-ready"/"HIRE-READY"/"goal line" | pending |
| T6 | Refresh cadence works | Edit a source % / Building step, republish | Served page reflects the new value with no template edit | pending |
| T7 | Publish hygiene & continuity | Publish script | Exits 0; served page re-tokenized (green header, white cards preserved); `openspec validate --changes market-demand-section` clean | pending |