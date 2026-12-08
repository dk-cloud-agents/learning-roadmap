# Design

## Approach
Add the "Cutting edge" section to the existing data-driven pipeline. Edit three places TOGETHER or the publish script breaks (per the ai-learning-coach builder-contract pitfall): (1) a markdown source, (2) the publish builder, (3) the template section marker + styling.

## 1. Data source
Add a `## Market demand` table to `learning_roadmap.md` (schema-per-row, kept simple and markdown-table shaped like the other sourced tables):

```
## Market demand (re-scan every ~4 weeks; source = job-market analysis, SCRUM-12)

| Skill | % of PO postings | % of AI-eng postings | Dot | Building step | Why it matters |
|-------|------------------|----------------------|-----|---------------|----------------|
| Agentic & orchestration | 50 | 88 | green | multi-agent orchestration — running cos + PO-buddy agents as one team | where you already lead; keeps it cutting-edge |
| LLM | 40 | 62 | grey | a prompt-engineering foundation, then codify your SDD prompt patterns | structuring what you run daily |
| AI evaluation & quality | 60 | 38 | grey | an LLM-eval harness that scores the coach reports | the #1 ask now |
```

`Dot` is a rendering hint (green = lead/holding, grey = building). Only skills D K keeps running the scan for stay listed; parked ones drop out.

## 2. Publish builder
- add `MARKET_MD` = `/opt/data/learning_roadmap.md` (or the dedicated source file) constant.
- `build_market_demand(md)` parses the table → emits `<div class="md-card"><details><summary>…</summary><div class="body">…</div></details></div>` per row, wrapped in the section chrome (label + footer). Emits plain HTML (no `=`/`+` pitfalls).
- register it in `BUILDERS` and extend every builder lambda's signature chain to accept the new arg (a mixed set raises TypeError), and pass the source in `build_data`/`main` `read_md(...)`.
- `_check_sections` requires the new `<!--SECTION:market_demand-->` marker to exist in the template or publish exits 1 (by design).

## 3. Template
- Add an empty `<section><div class="sec-label">Cutting edge &#8212; the skills the market is moving toward…</div><!--SECTION:market_demand-->…footer…</section>` block between Learning Portfolio and Next steps.
- Add the details-card CSS to the template `<style>` (white card, `1px #e6e8e6`, radius 12px, muted label, green/muted dot with `min-width:14px;flex-shrink:0` so it never ellipse-squeezes — the v3 mockup bug). No other changes to body or JS.

## Known constraints carried over
- **Simple one URL/source cell rule** and plain-language copy (no `PO`/`SDD` without expansion) apply to the new section's copy.
- The section is data-driven; the "Cutting edge" tagline is fixed wording (proposal), the underlying skill list is live from the source.
- Mobile-first verify at ~390px; native `<details>` gives tap-to-expand with zero JS.

## Implementation steps
1. Add source + builder + template marker + CSS.
2. Fixture-test the builder off-line (edit an in-memory source row, build, assert the emitted section changed, restore).
3. Run `publish_learning_roadmap.py`; grep the served page for the new section, a source-driven value, and the absence of "hire-ready".
4. Headless mobile probe (~390px): `scrollWidth == innerWidth`, details expand on tap.