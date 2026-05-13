# Changelog

All notable changes to the Competitor Strategy Assessment skill are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [2.0.0] — 2025-05

### Changed — Architecture
- **Fundamental shift: Claude now gathers evidence, not the PM.**
  v1 required the PM to supply competitive signals before analysis could begin.
  v2 flips the model — intake collects only what Claude can't search for
  (your product context), and Claude researches the competitor itself.

- **Phase 0 split into context resolution + intake.**
  The skill now checks `company-context.md` and Claude memory before asking
  any product context questions. If context is on file, Part 2 of intake is
  skipped entirely. Only the request details (competitor, feature, trigger,
  timeline) are always asked.

### Added
- **`assets/company-context.md`** — Structured product context template.
  Fill in once; read on every invocation. Covers ICP, moat, GTM motion,
  brand position, retention situation, prior competitive decisions, and
  key competitors. Designed for team sharing via version control.

- **`assets/context-resolution.md`** — Three-source priority cascade for
  resolving product context: company-context.md file → Claude memory →
  full intake. Includes staleness detection (flags context >3 months old),
  conflict resolution logic, and memory storage format for personal use.

- **`references/search-strategies.md`** — Per-signal query construction
  patterns and extraction rules for all six signal types. Encodes *how*
  to search, not just what to look for — specific query patterns per signal
  that return usable results rather than noise.

- **`scripts/research-agent.md`** — Instructions for deploying a parallel
  research artifact using the Anthropic API. Runs all signal searches
  simultaneously rather than sequentially; returns a structured evidence
  bundle with human review checkpoint before analysis proceeds.

- **`references/output-templates.md`** — All structured output formats
  consolidated in one file: Q1/Q2/Q3 finding blocks, Final Gate Summary,
  and recommendation type guide.

- **`[EVIDENCE BUNDLE]`** as a first-class intermediate artifact, shown to
  the PM before analysis begins. Human review checkpoint catches signal
  misidentification before it propagates into findings.

- **Prior decision surfacing** — if `company-context.md` contains a
  `prior_decision_N` entry matching the current request, the skill surfaces
  it immediately before proceeding. Prevents re-analysis of closed decisions.

- **Cross-signal validation rules** in search-strategies.md: convergence
  check, recency weighting, anti-pattern flags (hype without traction,
  stealth investment signals, single-source fragility).

### Removed
- Passive evidence collection from intake (PM no longer asked to supply
  G2 reviews, job posting data, win/loss reports before analysis begins)

---

## [1.0.0] — 2025-05

### Initial release

- Three-question framework: competitor results → situational similarity →
  mechanism fit
- Structured intake collecting both request details and competitive evidence
  from the PM
- Q1 analysis: traction separation (visibility vs. adoption), signal
  triangulation across 7 source types, causal mechanism identification
- Q2 portability matrix: five dimensions (customer, brand/trust, product
  moat, operational/GTM, market timing) with hard and soft disqualifiers
- Q3 mechanism map: six-step chain from segment specification through
  full causal statement, plus displacement test (four activation energy
  categories)
- Final Gate Summary: 400-word shareable artifact with recommendation,
  rationale, key unknowns, and confidence summary
- Quick mode (3 signals, ~15 min) and Deep mode (full analysis)
- Confidence calibration: Confirmed / Probable / Inferred / Speculative
  applied throughout with explicit basis statements
- Recommendation types: Build / Investigate First / Don't Build + Reframe /
  Monitor with specific guidance for each

---

## Versioning Convention

**Major (X.0.0):** Architectural changes — new phases, new data sources,
fundamental changes to how context is resolved or findings are structured.

**Minor (1.X.0):** New signal types, new portability dimensions, new
recommendation logic, new output formats.

**Patch (1.0.X):** Wording improvements, query pattern updates, staleness
threshold adjustments, bug fixes in extraction rules.
