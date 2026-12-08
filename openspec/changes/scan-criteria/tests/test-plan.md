# Test Plan — scan-criteria

| # | Test case | Input | Expected outcome | Status |
|---|-----------|-------|------------------|--------|
| T1 | Info icon renders | Publish + inspect served page | ℹ️ (`&#8505;`) present beside the Cutting edge heading | PASS |
| T2 | Data-driven titles | Render | Served page shows the §8 role titles ("AI Product Owner; …"); the raw template contains none (grep = 0) | PASS |
| T3 | Collapsed by default + expands | Headless probe on served page | `.scan-info details.open === false` initially; clicking the summary sets it open and the "Scan criteria" dropdown (titles) is revealed | PASS |
| T4 | Refresh from source | Edit the §8 scan-criteria line, republish | Served page reflects the edited titles with no template edit | pending (depends on the recurring scan) |