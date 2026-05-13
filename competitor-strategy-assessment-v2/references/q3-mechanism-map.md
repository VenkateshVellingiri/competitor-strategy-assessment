# Q3: How Would This Specifically Help Us?

Input: `[INTAKE]` + `[Q1 FINDING]` + `[Q2 FINDING]`
Output: `[Q3 FINDING]`

Only run Q3 if Q2 portability is Portable or Partially Portable.

The core challenge: this question gets answered with outcomes instead of mechanisms.
"It would help us win more deals" is a hope. A real answer traces the causal chain
from shipping this feature to a specific metric moving, through a specific behavior
change, in a specific customer segment, with named dependencies.

---

## Step 1: Segment Specification

Name the customer segment more precisely than your ICP.

Required precision:
- Role + seniority + team configuration + company stage
- Specific workflow or task they're doing when this feature matters
- Frequency of the situation (daily / weekly / quarterly)
- Stakes when they can't do this well today

If you end up writing "all customers" or "most enterprise customers," you haven't
done this step. Features that claim to help everyone measure impact on no one.

Cross-check: Does this segment match Q1's mechanism target persona?
If not, name the discrepancy — you may be solving a different problem than the
competitor, which can be good (asymmetric) or bad (wrong bet).

---

## Step 2: Job-to-be-Done

State in customer language, not product language.

Bad: "Streamline procurement workflow automation"
Good: "Get a PO approved before the vendor's quote expires"

Test: could a customer say this sentence themselves, without knowing your product?
If not, rephrase.

Cross-check with Q2 Customer dimension: Does this job exist in your customer base
at the same intensity it exists in the competitor's? If Q2 showed a behavior gap,
note that the frequency or urgency may differ — which affects the ROI of building.

---

## Step 3: Current Workaround

What does the target segment do today to accomplish this job?

Map it:
- What tools? (Spreadsheet, email, another product, manual process, nothing)
- What does it cost them? (Time, error rate, consequence of failure)
- Is the workaround inside your product, adjacent, or entirely outside?
- Is it a paid competitor tool with contract obligations?

**ROI ceiling principle:** The maximum value of your feature is bounded by the
cost of the current workaround. A 30-min/week workaround with low error rate ≠
a $500K problem. A workaround that fails 20% of the time with major downstream
consequences = real leverage.

**Workaround location determines adoption likelihood:**
- Inside your product (manual hack): Highest. No displacement, no behavior change.
- Spreadsheet/email: Medium. Behavior change required but no switching cost.
- Paid competitor tool: Lowest. Contract timing, switching cost, inertia resist you.

---

## Step 4: Value Chain Stage

One primary bet. Don't list all four.

**Acquisition:** Feature brings in customers who currently won't choose you.
Needs: Win/loss data showing it's a stated selection criterion.
Risk: Acquisition-first features rarely retain customers who chose you only for that.

**Activation:** Helps new customers reach value faster.
Needs: Evidence that time-to-value is a retention driver in your cohorts.
Risk: Limited impact if activation rates are already healthy.

**Retention:** Reduces churn in a specific segment.
Needs: Churn analysis showing this problem area correlates with departure.
Risk: Retention features can mask other churn drivers — confirm causation not correlation.

**Expansion:** Unlocks upsell to higher tier or adjacent product.
Needs: Evidence this unblocks a currently stalled conversation.
Risk: Requires a healthy retained base to land on.

---

## Step 5: Full Causal Chain

Write it as a falsifiable statement. Every bracket must be filled.

> "Customers in [specific segment], who currently [current workaround with cost],
> will use [feature] to [accomplish specific job]. This will [reduce/increase]
> [specific metric] in that segment from approximately [current baseline] to
> approximately [expected state], because [the mechanism by which the behavior
> change produces the metric change]."

**Weak:** "Mid-market customers will manage procurement better, improving retention."

**Strong:** "Procurement managers at Series B-D companies — our fastest-churning
segment at 18% annually — currently route PO approvals through email chains,
causing 20% of approvals to miss quarter-end cutoffs. Using this feature, they'll
close approvals inside the product. This removes the #2 cited churn reason in
that segment (~230 accounts). Resolving it for half of at-risk accounts recovers
an estimated $1.4M ARR."

Numbers don't need to be precise. They need to be directionally defensible.
If you have no basis for estimates, say so and name what data you'd need.

---

## Step 6: Dependency Mapping

What else must be true in your product and customer base for this to hold?

**Product dependencies:** What must customers already be using or have set up?
What % of your active base is in the prerequisite state today?

**Adoption dependencies:** What behavior change does this require?
Who in the customer organization needs to adopt it? Do they have the authority?

**Integration dependencies:** Does this require external system connections?
Who owns implementation and what does it cost?

State as: "For this mechanism to hold, [X% of relevant accounts] must [have adopted
workflow Y], and [Z persona] must [have authority]. Currently ~[estimate]% of the
target segment is in the prerequisite state."

---

## Displacement Test

After completing the mechanism map, determine activation energy category:

**Category 1 — Replacing your own workaround:** Customers do this manually in your
product today. Activation energy: Low. Adoption risk: Low.

**Category 2 — Replacing a spreadsheet/email process:** Behavior lives outside
your product. Activation energy: Medium. Adoption risk: Medium.

**Category 3 — Replacing a paid competitor tool:** Customer has a contract, a
relationship, a trained team. Activation energy: High. Displacement takes 12-24 months.

**Category 4 — Creating new behavior:** Customers don't do this at all today.
Activation energy: Very High. This is category creation, not competitive response.
Almost always the wrong framing for a competitive feature request.

---

## Q3 Confidence Rubric

| Level | Criteria |
|---|---|
| **High** | Segment specified precisely. Job validated by customer data. Workaround cost quantified. Causal chain has numbers. Dependencies mapped with estimates. |
| **Medium** | Segment specified. Job validated qualitatively (Signal 6 or customer interviews). Chain directionally sound. Dependencies identified, not estimated. |
| **Low** | Segment partially specified. Job inferred from competitive signals, not your customers. Chain logical but no data. Dependencies named but unassessed. |
| **Insufficient** | Chain cannot be completed. Segment is "all customers." No customer data. |

At Low: output a discovery plan, not a build recommendation. Name the 2-3 pieces
of evidence that would bring this to Medium, and the fastest path to getting them.
