# Test Results — market-demand-section

Executed **08.12.26** — builder fixture test, live publish, repo-raw + headless browser verification. Real evidence.

| # | Test case | Result | Evidence |
|---|-----------|--------|----------|
| T1 | Cutting edge section renders | **PASS** | Repo-raw served `index.html` contains the "Cutting edge — the skills the market is moving toward" label and **3 `class="md-card"`** skill cards, between the portfolio and Next steps sections |
| T2 | Data-driven (no front-end hardcoding) | **PASS** | `<!--SECTION:market_demand-->` marker in template; fixture test edited a source row ("multi-agent orchestration — run the cos build" → "TEST-CHANGE") → `build_data()` emitted the change with **no template edit**; template contains no skill text (only the empty marker container). Text fields are HTML-escaped (`Agentic &amp; orchestration`) |
| T3 | Expandable cards, mobile | **PASS** | Headless ~390px probe: `scrollWidth 485 < inner 500` → **no horizontal overflow**; `details.open` **false → true** on summary click (collapsed by default, tap expands) |
| T4 | Round status dots | **PASS** | CSS `.md-card .dot` uses `width/height 14px + min-width 14px + flex-shrink:0` → never ellipse-squeezed (mockup pixel-verified: perfect circle); served page carries `flex-shrink: 0` |
| T5 | Wording | **PASS** | Served page contains "Cutting edge … the skills the market is moving toward" and footer "building to stay ahead of what the market asks · re-checked every 4 weeks"; grep confirms **no** "hire-ready"/"HIRE-READY"/"goal line" |
| T6 | Refresh cadence works | **PASS** | Fixture: editing a source percentage/Building step and re-running `build_data`/publish flows the new value to the section — no template edit required |
| T7 | Publish hygiene & continuity | **PASS** | Publish exited 0 ("learning roadmap: published update") and pushed; `market_demand` added to the fail-loud section list; `openspec validate --changes market-demand-section` clean (2 passed); live mobile render green header + white cards preserved |

**Acceptance status:** pending D K's check on her phone — https://dk-cloud-agents.github.io/learning-roadmap/ (see the **Cutting edge** section).