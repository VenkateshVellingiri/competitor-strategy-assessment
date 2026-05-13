# Competitor Strategy Assessment — Claude Skill

A Claude skill that actively researches and assesses competitor moves before
you commit roadmap resources to respond to them. Built around one core idea:
*"our competitor is doing it"* is not a strategy argument — it's the start of
three questions that most teams never actually answer.

---

## What It Does

When a PM, sales rep, or exec brings a competitor feature as a build justification,
this skill runs a structured three-question assessment:

1. **What results is the competitor actually getting — and why?** (Not just that the
   feature exists, but whether it's working, and the causal mechanism behind it)
2. **How similar is their situation to ours?** (Across customer profile, brand,
   product moat, GTM motion, and market timing)
3. **How would this specifically help us?** (A mechanism chain from "we ship this"
   to a named metric moving, for a named segment, with named dependencies)

The skill actively gathers competitive intelligence via web search across six signal
types — review site traction, job postings, pricing tier signals, case study investment,
market/press signals, and your own customer segment signals. You provide context about
your product once. The skill finds the competitor data itself.

Output is a calibrated recommendation — Build / Investigate First / Don't Build +
Reframe / Monitor — with explicit confidence levels and a shareable Final Gate Summary.

---

## Installation

### Prerequisites
- Claude.ai account (Pro or Team)
- Code execution enabled: **Settings → Capabilities → Code execution**

### Install the skill
1. Download `competitor-strategy-assessment-v2.skill` from [Releases](../../releases)
2. Go to **claude.ai → Profile → Settings → Features → Skills**
3. Upload the `.skill` file

### Fill in your product context (do this once)
Open `assets/company-context.md` inside the skill folder and fill in your product
details. This file is read on every invocation — once it's filled in, the skill
never asks you for product context again.

See [Setting Up Company Context](#setting-up-company-context) below.

---

## Triggering the Skill

The skill triggers automatically on phrases like:

- *"Our competitor just shipped X and we're losing deals"*
- *"Should we build Y because [competitor] has it?"*
- *"Sales is asking us to match [competitor]'s feature"*
- *"We need to respond to [competitor]'s announcement"*
- *"Close the competitive gap on Z"*

Or invoke it directly:
> *"Run a competitor strategy assessment on Coupa's new AI supplier risk scoring.
> We lost three deals last quarter where it came up."*

---

## Setting Up Company Context

The `assets/company-context.md` file is how the skill knows about your product
without you repeating yourself every time. It maps directly to the portability
scoring and mechanism analysis the skill runs internally.

### Fields to fill in

| Field | What it needs | Example |
|---|---|---|
| `company_name` | Your company name | `"Acme Procurement"` |
| `product_name` | The specific product | `"Acme Procure"` |
| `icp_role` | Primary buyer/user role | `"VP of Procurement"` |
| `icp_company_size` | Target company size | `"500–5000 employees"` |
| `primary_moat` | Why customers stay | `"Deepest ERP integration coverage..."` |
| `gtm_motion` | How you sell | `"Sales-led, ACV $45K–$180K"` |
| `brand_perception` | How customers describe you | `"Easier than Ariba, more serious than Zip"` |
| `known_churn_drivers` | Top reasons customers leave | `"Implementation complexity, ERP sync issues"` |

### Prior decisions

The `prior_decision_N` fields let you record past build/no-build decisions on
competitive features. The skill surfaces these immediately if the current request
matches a prior decision — preventing expensive re-analysis of closed questions.

```yaml
prior_decision_1:
  feature: "AI-powered supplier risk scoring"
  competitor: "Coupa"
  decision: "deferred"
  rationale: "Insufficient customer demand signal in our segment at the time"
  date: "2024-11"
```

### Team usage

The `company-context.md` file is designed to be shared. Check it into this repo.
When teammates install the skill and have the filled-in file in the assets folder,
they get zero-friction invocations from day one — no intake questions, straight to
research.

**Ownership:** Assign one person to keep it current (suggested: quarterly review).
See the `maintained_by` and `last_updated` fields at the bottom of the file.

---

## Assessment Modes

| Mode | When to use | Signal types | Time |
|---|---|---|---|
| **Quick** | Sales response, timeline < 1 week, small scope | 3 signals | ~10 min |
| **Deep** | Roadmap decision, exec pressure, >2 sprint weeks | 6 signals | ~20 min |

Deep is the default. The skill recommends a mode based on your decision context.

---

## Output Structure

Every assessment produces:

**Intermediate findings** (shown during analysis)
- `[EVIDENCE BUNDLE]` — raw research output across all signal types, with verdict and source per signal
- `[Q1 FINDING]` — traction verdict, evidence quality, causal mechanism
- `[Q2 FINDING]` — portability scores across five dimensions, disqualifiers
- `[Q3 FINDING]` — mechanism chain, displacement category, confidence

**Final Gate Summary** (the shareable artifact)
```
COMPETITOR STRATEGY ASSESSMENT — FINAL SUMMARY
Competitor / Feature / Date / Mode / Evidence quality

Q1 — What results are they getting?
Q2 — How similar is their situation to ours?
Q3 — How would this specifically help us?

RECOMMENDATION: Build / Investigate First / Don't Build — Reframe / Monitor
[Rationale + condition under which this changes]

KEY UNKNOWNS THAT WOULD CHANGE THIS ASSESSMENT
CONFIDENCE SUMMARY
```

---

## File Structure

```
competitor-strategy-assessment-v2/
├── SKILL.md                          # Orchestration: four-phase process definition
├── assets/
│   ├── company-context.md            # ← Fill this in once for your product
│   ├── context-resolution.md         # How Claude finds and applies product context
│   └── input-intake.md               # Intake questions (partial if context on file)
├── references/
│   ├── search-strategies.md          # Query patterns + extraction rules per signal type
│   ├── q1-analysis.md                # Traction separation + causal mechanism logic
│   ├── q2-portability-matrix.md      # Five-dimension portability scoring
│   ├── q3-mechanism-map.md           # Mechanism map + displacement test
│   └── output-templates.md           # All finding block and summary formats
└── scripts/
    └── research-agent.md             # Parallel research artifact (faster mode)
```

---

## Confidence Calibration

The skill never presents inferred findings as confirmed. Every finding block
carries an explicit confidence level:

| Level | Meaning |
|---|---|
| **Confirmed** | 3+ independent signals agree. Direct customer evidence present. |
| **Probable** | 2+ signals converge. Mechanism logically sound with data. |
| **Inferred** | Single signal or strong structural inference. No customer data. |
| **Speculative** | First-principles reasoning. No external signal. |

A well-calibrated Thin assessment beats an overconfident Strong one.

---

## Background

This skill is grounded in three documented cases of companies that copied competitor
strategies without answering the three questions:

- **JC Penney / Apple** ($4.3B loss): Copied Apple's no-discount pricing without
  Apple's brand moat or customer relationship
- **Microsoft Kin / iPhone** (~$1B, 48-day product life): Copied iPhone's category
  without iPhone's software ecosystem
- **The Gap / Zara**: Copied fast fashion positioning without Zara's near-shored
  supply chain

The pattern in each: teams saw the competitor's visible output and assumed the
strategy was portable. None answered whether the result was real, whether the
situation was comparable, or whether the mechanism would work in their context.

---

## Contributing

PRs welcome for:
- Additional signal types in `search-strategies.md`
- New portability dimensions in `q2-portability-matrix.md`
- Industry-specific context templates (e.g., `company-context-saas.md`,
  `company-context-marketplace.md`)
- Additional case studies for the background section

---

## License

MIT
