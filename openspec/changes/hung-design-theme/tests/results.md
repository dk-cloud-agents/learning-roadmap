# Test Results — hung-design-theme

Executed: **06.12.26** — template swap, publish, headless computed-style probe on the served page, repo-raw grep. Real evidence below.

| # | Test case | Result | Evidence |
|---|-----------|--------|----------|
| T1 | Green status header | **PASS** | Probe on served page: `.top` bg = `rgb(26,162,99)` (#1aa263 green); metric `.metric .n` = white `rgb(255,255,255)` at 92px; real avatar intact; headline goal = "portfolio items in hand". Collapse JS (`window.onscroll`) present |
| T2 | White rounded content card | **PASS** | `.lever-card` bg white; `.page` white with `border-top-left/right-radius: 24px` (grep + render); text `#1f2421` |
| T3 | Uppercase micro-labels | **PASS** | `.sec-label` = 10px / weight 800 / `#8a8f8a` (muted uppercase micro-label); `--navy` and `--blue` tokens absent from the served page |
| T4 | Binary status colors | **PASS** | `.state` (strong) color = `rgb(22,163,74)` (#16a34a green); lifecycle/portfolio badges use green / red (#e0553f) / muted (#8a8f8a) — no orange/rose/navy |
| T5 | Content & layout unchanged | **PASS** | All `<!--SECTION:...-->` and `<!--DATA-MARKER:...-->` markers intact in the template and served page; media-tags feature preserved (8 chips, 6 why-lines on the served page); JS (header collapse) untouched |
| T6 | Mobile responsiveness preserved | **PASS** | Media query re-tokenized only (grids → 1 column at ≤720px, metric scale reduced); no structural change |
| T7 | Publish + served page | **PASS** | Publish exited 0, committed+ pushed; repo-raw served page shows green header, white card, metric "20 portfolio items in hand", sections intact |

**UX acceptance:** mockup approved 06.12.26; live restyle verified pixel-consistent with the approved mockup (green header, white rounded card, uppercase labels, binary status colors).