# Q2: How Similar Is Their Situation to Ours?

Input: `[INTAKE]` (PM's context) + `[Q1 FINDING]` (competitor's mechanism + customer profile)
Output: `[Q2 FINDING]`

The core challenge: teams compare on visible dimensions — same category, similar ACV.
The dimensions that determine whether a strategy transfers are mostly invisible from
the outside, and the Q1 mechanism is your sharpest lens for finding them.

---

## Pre-Assessment: Mechanism-First Focus

Before scoring all five dimensions, extract the critical dependencies from Q1:

- What customer behavior does the mechanism require? → Score Customer Dimension first
- What product capability does the mechanism depend on? → Score Product Moat first
- What distribution model does it assume? → Score Operational/GTM

Disqualifiers almost always live in these three. Score them with highest rigor.

---

## Dimension 1: Customer

The most frequently misassessed dimension. Same industry ≠ same customer.
Four sub-factors. All four must match substantially for High Similarity.

**Persona match:** Same job title, seniority, team function, reporting structure,
and performance metrics? Use the persona identified in Q1's mechanism vs. the PM's
ICP from `[INTAKE]`.

**Problem match:** Does your customer experience this exact problem at the same
frequency and urgency? The customer segment signal from the evidence bundle (Signal 6)
is your primary data source here. If Signal 6 was not run (Quick mode), note
this gap explicitly.

**Behavior match (mechanism-critical):** Are your customers already doing the
prerequisite behavior the Q1 mechanism requires? What % of your active base is
in the relevant workflow? If this is Low, it's a near-automatic disqualifier.

**Maturity match:** Same product sophistication and adoption depth? A feature
requiring mature workflow adoption fails in an immature user base even if the
persona matches perfectly.

Scoring: High = all four match. Medium = 2-3 match with one meaningful gap.
Low = persona matches on paper but problem, behavior, or maturity diverges.

**Disqualifier:** Behavior match Low + Q1 mechanism requires that behavior = Not Portable.

---

## Dimension 2: Brand & Trust

Underweighted in most assessments. It ended JC Penney.

**Perceived tier:** Same market tier (premium / mid-market / value)?
Use `[INTAKE]` brand position vs. competitor.

**Trust type:** Innovation trust, reliability trust, price trust, or category leadership?
A feature reinforcing innovation trust lands differently on a product seen as "safe."

**Brand permission:** Will this feel native to your product or confusing?
If customers wouldn't expect you to build in this direction, adoption will be slower
regardless of feature quality.

Scoring: High = same tier, same trust type, feature direction is on-brand.
Medium = same tier, different trust type, or adjacent direction.
Low = different tier, different trust, or feature creates brand confusion.

Note: Low Brand similarity is a cost factor (more positioning/comms investment),
not a hard disqualifier.

---

## Dimension 3: Product Moat

**Moat type match:** What is the competitor's primary moat — and yours?
(Data network effects / workflow lock-in / ecosystem / brand / switching costs /
technical differentiation.) Same type = the feature can reinforce your moat too.
Different type = the feature may be orphaned from your core value.

**Feature relationship to moat:** Is this feature deepening their moat (most common)
or opening a new one? If deepening: does your equivalent moat support the same feature?
If opening a new one: this is a strategic pivot — respond to the direction, not just
the feature.

**Data and context dependency:** Does this feature require data they've accumulated
that you haven't? Integrations they have that you don't? If yes, you're building a
shallower version of the feature even if the UI looks identical. Name the gap explicitly.

Scoring: High = same moat type, feature extends yours naturally, no data gap.
Medium = different moat types but feature is independently viable; some data gap.
Low = competitor's moat enables this feature in ways yours doesn't; significant gap.

**Disqualifier:** If feature value depends primarily on data/network effects they
have and you don't, and closing that gap takes >12 months, call Not Portable.

---

## Dimension 4: Operational & GTM

The Zara dimension. Invisible from outside. Almost always underestimated.

**Distribution model:** PLG spreads features differently than sales-led. A feature
that lands via viral product usage needs to be sold in a sales-led motion — different
cost structure, different time to adoption.

**Implementation complexity:** If their customers self-onboard and yours require
implementation support, the unit economics of this feature differ substantially.

**Support and success model:** High-touch features change CSM ratios and margin
profiles. If their feature requires low support and yours will require high support
due to customer sophistication differences, model that cost explicitly.

**Build capability:** Can you build to comparable quality given your current team
and infrastructure? Be honest about infrastructure dependencies.

Scoring: High = same GTM, comparable implementation/support, team can build to parity.
Medium = GTM differs in ways affecting adoption; some infrastructure work.
Low = fundamentally different GTM or support model; significant infrastructure gap.

Note: Low Operational similarity means you're inventing your own version, not
copying theirs. Scope the real cost. It's a cost flag, not a veto.

---

## Dimension 5: Market Timing

**Market maturity:** Is the problem at the same stage of customer awareness?
Early markets need features that name the problem. Late markets need features
measurably better than entrenched alternatives.

**Competitive saturation:** Were they first to market, or is this becoming table stakes?
Table stakes changes the question from "should we build this" to "how fast."

**Your product stage:** Does adding new scope extend your core value or spread
resources across an already-wide surface?

Scoring: High = same maturity, still differentiating, product stage supports expansion.
Medium = more mature for you, approaching table stakes, neutral product stage.
Low = table stakes already (catch-up, not competition), product stage argues against scope.

---

## Disqualification Logic

**Hard disqualifiers — Not Portable regardless of other scores:**
1. Customer behavior match Low AND Q1 mechanism depends on that behavior
2. Product moat data/context gap cannot close in <12 months
3. Your customers don't experience the underlying problem (confirmed by Signal 6)

**Soft disqualifiers — flag, don't auto-disqualify:**
1. Brand & trust Low → flag as positioning risk and extra comms cost
2. Operational/GTM Low → flag as real-cost underestimation risk
3. Market Timing Low → flag as "table stakes catch-up" vs. "competitive differentiation"

---

## Portability Summary

| Verdict | Criteria |
|---|---|
| **Portable** | No hard disqualifiers. Customer + Product Moat both Medium or High. |
| **Partially portable** | No hard disqualifiers. One of Customer or Product Moat is Low. |
| **Not portable** | Any hard disqualifier. Or Customer Low AND Product Moat Low. |

---

## When Not Portable: The Reframe

Not portable doesn't mean the competitor's move is irrelevant. Extract:
- What customer problem is their move responding to?
- Is that problem growing in your market even if you'd solve it differently?
- What asymmetric position could you take that plays to your moat?

Document as the **Reframe** in synthesis. A not-portable competitor move
handled correctly becomes a positioning opportunity.
