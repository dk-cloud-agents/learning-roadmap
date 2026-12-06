# Tasks

## 1. Apply the theme

- [x] 1.1 Swap the `<style>` block of `/opt/data/learning_roadmap_diagram.html` for the approved Hung-token stylesheet (identical to the mockup); confirm no body/marker/JS change.

## 2. Verify

- [x] 2.1 Render + headless probe: header green `#1aa263` with white metric text ("N portfolio items in hand"), white rounded content card, sections render, collapse CSS present.
- [x] 2.2 Publish (`publish_learning_roadmap.py`); verify served page re-tokenized and content intact (grep tokens + markers).

## 3. Tests + validate

- [x] 3.1 `tests/test-plan.md` present; execute after implementation and fill `tests/results.md` with real evidence; `openspec validate --changes hung-design-theme` clean.

## 4. Ship

- [x] 4.1 Commit + push; present live result + test report; on acceptance archive the change.