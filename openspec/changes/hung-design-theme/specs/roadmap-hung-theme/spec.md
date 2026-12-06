# roadmap-hung-theme Specification

## ADDED Requirements

### Requirement: Hung's design theme on the learning roadmap
The learning roadmap report SHALL render with Hung's report design tokens as documented in `DESIGN_GUIDE.md`, while keeping its existing layout, section order, content, section markers, and mobile-responsive behavior unchanged.

#### Scenario: Green status header with white metric
- **WHEN** the roadmap loads
- **THEN** the fixed header is a green band (`#1aa263`) with white text: tagline, real circular avatar, and a large headline metric (`<N> portfolio items in hand`) styled at Hung's type scale; the header collapses to a slim line on scroll using the same approved pattern

#### Scenario: White rounded content card
- **WHEN** the roadmap's content renders
- **THEN** the sections sit on one white content card with Hung's 24px rounded top corners and the `#1f2421` ink/accent palette, uppercase micro-labels, and the system font stack

#### Scenario: Binary status colors
- **WHEN** status badges render
- **THEN** strong/live → green (`#16a34a`/`#22c55e`), early/needs-attention → red (`#e0553f`), in-progress/neutral → muted (`#8a8f8a`) — no third palette

#### Scenario: No content or layout change
- **WHEN** the theme is applied
- **THEN** the document's section markers, data markers, JS (header collapse), and page structure are identical to before; only the `<style>` token layer changes, and the sections still render in the same order with the same data