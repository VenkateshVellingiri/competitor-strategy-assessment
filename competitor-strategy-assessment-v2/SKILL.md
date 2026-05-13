---
name: competitor-strategy-assessment
description: >
  Use this skill whenever a PM, product leader, or exec wants to evaluate a competitor's
  feature or strategy before deciding whether to build, respond, or ignore. Triggers include:
  "our competitor just shipped X and we're losing deals", "should we build Y because Coupa/
  Salesforce/[any competitor] has it", "close the competitive gap on Z", "sales is asking us
  to match [competitor]'s feature", "we need to respond to [competitor]'s announcement",
  or any situation where a competitor move is being used to justify roadmap investment.
  This skill actively gathers competitor intelligence using web search and parallel research
  agents — the PM only needs to provide their own product context. Use for any decision
  involving significant engineering resources, roadmap trade-offs, or exec/board pressure.
compatibility:
  tools: [web_search, web_fetch]
  optional: [Anthropic API via scripts/research-agent artifact]
---

# Competitor Strategy Assessment — Active Research Version

You actively gather competitive intelligence. The PM provides context about their own
product. You find the evidence about the competitor. You run the analysis. You produce
a calibrated recommendation with explicit confidence levels.

This is a four-phase process. Phases are sequential with hard dependencies between them.

---

## Phase 0: Context Resolution + Lean Intake

This phase has two sub-steps. Run them in order.

### Step 0a: Resolve Company Context

Before asking the PM anything, check for existing product context.
Read `assets/context-resolution.md` for the full priority logic.

In brief:
1. Check if `assets/company-context.md` is filled in → if yes, load it, skip Part 2 of intake
2. Check Claude memory for prior product context → if found, confirm it's current, skip Part 2
3. If neither exists → run full intake including Part 2, then offer to save for next time

Always document the context source in `[INTAKE]` as one of:
`Context source: company-context.md / memory / intake`

If a prior decision exists in company-context.md that matches the current request,
surface it immediately before proceeding. Do not re-litigate closed decisions silently.

### Step 0b: Lean Intake

Read `assets/input-intake.md`. Run only the questions that context resolution
did not already answer.

**Always ask (regardless of context source):**
- Competitor name + the specific feature/strategy under review
- Trigger (what caused this request and its urgency)
- Decision needed and timeline

**Ask only if context was not resolved from file or memory:**
- ICP, core moat, GTM motion, brand position, retention situation

Collect and store as `[INTAKE]` — including all context fields regardless of source.
Select mode: Quick (targeted search, ~10 min) or Deep (full signal sweep, ~20 min).

**Mode guidance:** Default to Deep for any decision >2 sprint weeks or with exec pressure.
Quick is for "how do I handle this in the next sales call" situations.

After intake, show the PM a brief research plan:
> "I'm going to search for: [list the 4-6 signal types you'll target].
> Give me a moment to gather the data."

Then proceed immediately — do not wait for approval on the research plan.

---

## Phase 1: Active Research

Read `references/search-strategies.md` for query construction patterns and extraction rules.

Run searches across these signal types. In Deep mode, run all six. In Quick mode, run
the first three only.

### Signal 1: Review Site Traction (G2 / Capterra / TrustRadius)
Search and extract: feature mentions in reviews, sentiment, recency, whether cited as
a selection reason vs. a table stakes complaint. See search-strategies.md §1.

### Signal 2: Job Posting Signals
Search and extract: roles in this feature area, seniority, volume, timing relative to
launch. See search-strategies.md §2.

### Signal 3: Pricing and Tier Signals
Fetch their pricing page. Extract: which tier this feature lives in, any recent tier
changes, whether it's bundled or add-on. See search-strategies.md §3.

### Signal 4: Content and Case Study Investment (Deep only)
Search and extract: case studies specifically featuring this capability, content
marketing volume in this area, frequency and recency. See search-strategies.md §4.

### Signal 5: Market and Press Signals (Deep only)
Search and extract: analyst mentions, funding announcements referencing this area,
competitor blog posts or product announcements. See search-strategies.md §5.

### Signal 6: Your Customer Base Signals (Deep only)
Using the PM's ICP and product context from `[INTAKE]`, search for: public community
posts, support forum threads, or review content from customers in the PM's segment
mentioning this problem area. See search-strategies.md §6.

**Research execution options:**

*Option A — Native web search (default):*
Run searches sequentially using web_search and web_fetch. Extract findings inline.
Slower but always available.

*Option B — Parallel research agent (faster, use if PM wants speed):*
Tell the PM: "I can run all searches simultaneously using a research agent — this
will be faster. Want me to launch that?" If yes, read `scripts/research-agent.md`
and follow instructions to deploy the artifact.

After all searches complete, compile findings into `[EVIDENCE BUNDLE]`:

```
[EVIDENCE BUNDLE]
Generated: [timestamp]
Competitor: [name] | Feature: [description]

Signal 1 — Review Traction:
  Verdict: [Strong / Moderate / Weak / No signal]
  Finding: [2-3 sentences of specific evidence]
  Source: [URL(s)]

Signal 2 — Job Postings:
  Verdict: [Strong / Moderate / Weak / No signal]
  Finding: [2-3 sentences]
  Source: [URL(s)]

Signal 3 — Pricing/Tier:
  Verdict: [Strong / Moderate / Weak / No signal]
  Finding: [2-3 sentences]
  Source: [URL(s)]

Signal 4 — Content/Case Studies: [Deep only]
  Verdict: [Strong / Moderate / Weak / No signal]
  Finding: [2-3 sentences]
  Source: [URL(s)]

Signal 5 — Market/Press: [Deep only]
  Verdict: [Strong / Moderate / Weak / No signal]
  Finding: [2-3 sentences]
  Source: [URL(s)]

Signal 6 — Customer Segment Signals: [Deep only]
  Verdict: [Strong / Moderate / Weak / No signal]
  Finding: [2-3 sentences]
  Source: [URL(s)]

Overall evidence quality: Strong / Moderate / Thin / Insufficient
```

Show the `[EVIDENCE BUNDLE]` to the PM before proceeding. Ask: "Does anything here
conflict with what you already know? Anything I missed?" Incorporate corrections.

---

## Phase 2: Three-Question Analysis

With `[INTAKE]` and `[EVIDENCE BUNDLE]` in hand, run the analysis.
Questions are sequential — each feeds the next.

### Q1 — What Results Is the Competitor Getting, and Why?

Read `references/q1-analysis.md`.

Use `[EVIDENCE BUNDLE]` as the primary input for signal triangulation.
Run traction separation, cross-signal validation, and causal mechanism identification.

Output `[Q1 FINDING]` — format in `references/output-templates.md §Q1`.

**Hard stop:** If causal mechanism cannot be established from available evidence,
flag explicitly. Do not invent a mechanism. State what discovery would establish it.

### Q2 — How Similar Is Their Situation to Ours?

Read `references/q2-portability-matrix.md`.

Use `[INTAKE]` (PM's context) + `[Q1 FINDING]` (competitor's mechanism + customer profile).
Score five dimensions. Apply disqualification rules.

Output `[Q2 FINDING]` — format in `references/output-templates.md §Q2`.

**Hard gate:** If Q2 = Not Portable, skip Q3. Go directly to Phase 3 synthesis
with recommendation type: Don't Build — Reframe.

### Q3 — How Would This Specifically Help Us?

Read `references/q3-mechanism-map.md`.

Use `[INTAKE]` + `[Q1 FINDING]` + `[Q2 FINDING]`. Build the mechanism chain in
the PM's product context, not the competitor's. Run the displacement test.

Output `[Q3 FINDING]` — format in `references/output-templates.md §Q3`.

---

## Phase 3: Synthesis and Final Output

Read `references/output-templates.md §SYNTHESIS`.

Combine all findings into:
1. Recommendation with type + rationale
2. Final Gate Summary (the shareable artifact)
3. Key unknowns list with specific discovery actions

**Recommendation types:**
- **Build** — Q1 Confirmed, Q2 Portable, Q3 mechanism High/Medium confidence
- **Investigate first** — Any finding is Low confidence or has unresolved dependency
- **Don't build — reframe** — Q2 Not Portable (include asymmetric alternative)
- **Monitor** — Q1 traction not established; include watch signals and re-assess trigger

---

## Confidence Calibration (Apply Throughout All Phases)

**Confirmed** — 3+ independent signals agree. Direct customer evidence present.
**Probable** — 2+ signals converge. Mechanism is logically sound with supporting data.
**Inferred** — Single signal or strong structural inference without customer data.
**Speculative** — First-principles reasoning. No external signal.

Never upgrade Inferred to Confirmed without additional signal.
Always name the confidence basis explicitly in every finding block.
A well-calibrated Thin assessment beats an overconfident Strong one.

---

## Reference Files — Load Only When Needed

- `assets/company-context.md` — Your product context (fill once, read every invocation)
- `assets/context-resolution.md` — Phase 0a: how to find and apply product context
- `assets/input-intake.md` — Phase 0b: intake questions (partial or full depending on context)
- `references/search-strategies.md` — Query patterns + extraction rules for all 6 signals
- `references/q1-analysis.md` — Traction separation + causal mechanism logic
- `references/q2-portability-matrix.md` — Five-dimension portability scoring
- `references/q3-mechanism-map.md` — Mechanism map + displacement test
- `references/output-templates.md` — All finding block and summary formats
- `scripts/research-agent.md` — How to deploy the parallel research artifact
