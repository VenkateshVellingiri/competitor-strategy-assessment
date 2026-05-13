# Q1 Analysis: What Results Is the Competitor Getting — and Why?

This file covers analysis logic only. Evidence gathering is done in Phase 1.
Input: `[EVIDENCE BUNDLE]`. Output: `[Q1 FINDING]`.

---

## Layer 1: Traction Separation

First pass on the evidence bundle: are you looking at a feature being *marketed*
or a feature that's *working*? These are different and the bundle's signals tell
you which.

**Working signals** (look for these in the bundle):
- Review traction: Strong or Moderate with positive recency
- Job postings: Senior roles, post-launch, scaling volume
- Pricing: Core tier placement or moved downward (broader access)
- Content: Multiple case studies with specific customer outcomes

**Marketing-only signals** (flag if only these are present):
- Press/announcement coverage without follow-up signals
- Pricing presence but no review mentions
- Content exists but no customer-specific case studies

**Failure signals** (flag if present):
- Reviews that mention the feature but describe abandonment or disappointment
- Job postings that shrank after launch (found via search date comparison)
- Feature mentioned in reviews as "missing" despite being on pricing page
- No content investment 6+ months post-launch

**Separation verdict:** If you have 2+ working signals → traction is real.
If only marketing signals → traction unconfirmed. If failure signals present →
note them explicitly, they don't disappear because other signals are positive.

---

## Layer 2: Cross-Signal Validation

Apply these checks before forming the traction verdict:

**Recency trajectory:** Are recent signals (last 6 months) stronger or weaker
than older ones? A declining trajectory matters even if the aggregate looks positive.

**Signal conflict check:** If strong reviews coexist with no job postings, name
the tension. Possible explanations: feature is good but not a strategic priority;
feature is working but team is small; hiring is happening under different titles.

**Source concentration risk:** If all positive signals come from one type (e.g.,
only G2 reviews, no other corroboration), cap confidence at Probable even if
those signals are strong.

**Anti-hype filter:** Funding announcements and press releases are the competitor's
narrative, not evidence. Weight them below reviews, job postings, and pricing changes.

---

## Layer 3: Causal Mechanism

This is the bridge between Q1 and Q2. You're answering: *why* does this feature
work, not just *that* it works. The why determines portability.

Work through this using the evidence bundle's customer-facing signals (reviews,
case studies, customer segment signals from Signal 6).

### Step 1: The Problem Being Solved

From review language and case study descriptions, state the problem in customer terms.
Not product language — customer language.

Bad: "Streamlines procurement risk workflows"
Good: "Procurement managers can't get board-level visibility into supplier concentration
risk without building spreadsheet models that take days and are usually wrong"

If you can't state this specifically from available evidence, note it as an unknown.

### Step 2: Who Experiences This Problem

From customer segment signals and any ICP data visible in reviews:
- What specific persona? (Title, seniority, company size if visible)
- In what specific workflow context?
- At what frequency and stakes?

### Step 3: The Activation Prerequisite

What must the customer already be doing in the product for this feature to matter?

This is the portability-critical question. Features that require prerequisite behaviors
only port to products where those behaviors exist.

Identify this from:
- How customers describe their workflow before using the feature
- What data the feature requires (visible in product screenshots or case studies)
- What the case study describes as the setup or onboarding path

### Step 4: The Product Context Dependency

What else in the competitor's product amplifies this feature's value?

Look for: existing data the feature draws on, integrations it uses, prior workflows
that make it more useful. If you can identify this, it tells you what you'd need to
replicate — or what gives you an inherent disadvantage if you don't have it.

### Mechanism Statement

Complete before writing the Q1 finding:

> "This feature works for [competitor] because their customers are [persona],
> who are already [specific behavior/workflow], and who use this to [specific outcome].
> It is amplified by [product context dependency if identified].
> Without [activation prerequisite], the feature would not produce the same result."

If you cannot complete this with specifics, state:
**"Causal mechanism not established — Q2 and Q3 will be lower confidence."**
Name what specific evidence would establish it.

---

## Q1 Evidence Quality Rubric

| Quality | Criteria |
|---|---|
| **Strong** | 3+ signal types confirm traction. Mechanism fully specified. At least one direct customer signal (reviews, case study, customer segment). |
| **Moderate** | 2 signal types agree. Mechanism specified with one unconfirmed dependency. Customer signal present but limited. |
| **Thin** | 1 signal type or multiple with no customer evidence. Mechanism inferred structurally. |
| **Insufficient** | Only press/announcement signals. No customer evidence. Mechanism speculative. |

At Insufficient: do not proceed to Q2 with a manufactured mechanism.
Recommend: specific discovery actions to raise to Thin or Moderate.
