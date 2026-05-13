# Output Templates

All structured output formats in one place. Use exactly as specified.
Deviation from format reduces downstream usability of findings.

---

## §Q1 — Q1 Finding Block

```
[Q1 FINDING]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Traction verdict:    Confirmed / Probable / Unconfirmed / Unclear
Evidence quality:    Strong / Moderate / Thin / Insufficient
Signals confirmed:   [list signal types that supported verdict]
Signals absent:      [list signal types that returned no signal]
Signal conflicts:    [any tensions between signals, or "None"]

Causal mechanism:
  Problem:           [customer-language problem statement]
  Persona:           [specific role + context]
  Prerequisite:      [behavior/workflow that must exist for this to work]
  Amplifier:         [product context dependency, or "Not identified"]
  Mechanism:         "[full mechanism statement, or 'Not established — reason']"

Confidence:          High / Medium / Low
Confidence basis:    [one sentence explaining why]
Key unknowns:        [what evidence would upgrade or downgrade this finding]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## §Q2 — Q2 Finding Block

```
[Q2 FINDING]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Portability scores:
  Customer:          High / Medium / Low
    Sub-factors:     Persona [H/M/L] | Problem [H/M/L] | Behavior [H/M/L] | Maturity [H/M/L]
    Note:            [key gap or alignment]

  Brand & trust:     High / Medium / Low
    Note:            [key gap or alignment]

  Product moat:      High / Medium / Low
    Note:            [key gap or alignment, data gaps if any]

  Operational/GTM:   High / Medium / Low
    Note:            [key difference and its cost implication]

  Market timing:     High / Medium / Low
    Note:            [stage, whether differentiating or table stakes]

Hard disqualifiers:  [triggered / none]
Soft flags:          [list any, or "none"]

Overall portability: Portable / Partially portable / Not portable
Strategy risk:       [what breaks if they proceed anyway despite gaps]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## §Q3 — Q3 Finding Block

```
[Q3 FINDING]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Target segment:      [specific persona + use case]
Job-to-be-done:      "[customer-language statement]"
Current workaround:  [what they do today + cost estimate]
Value chain stage:   Acquisition / Activation / Retention / Expansion
Primary bet:         [one sentence on why this stage, not others]

Causal chain:
  "[Segment X], who currently [workaround], will use [feature] to [outcome].
   This will [metric change] from [baseline] to [target] because [mechanism].
   Dependencies: [what else must be true]."

Dependency state:    [% of target base in prerequisite state, or "unknown"]
Displacement:        Category 1 / 2 / 3 / 4 — [activation energy implication]

Confidence:          High / Medium / Low / Insufficient
Confidence basis:    [one sentence]
Discovery needed:    [if Low/Insufficient: specific actions to improve confidence]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## §SYNTHESIS — Final Gate Summary

This is the shareable artifact. Usable as a Slack message, Notion doc, or leadership
one-pager. Always produce this regardless of recommendation.

```
╔══════════════════════════════════════════════════════════════╗
║         COMPETITOR STRATEGY ASSESSMENT — FINAL SUMMARY        ║
╚══════════════════════════════════════════════════════════════╝

Competitor:    [name]
Feature:       [specific description]
Date:          [date]
Mode:          Quick / Deep
Evidence:      [Strong / Moderate / Thin] across [N] signal types

────────────────────────────────────────────────────────────────
Q1 — WHAT RESULTS ARE THEY GETTING?
[2-3 sentences: traction verdict, evidence basis, causal mechanism
or explicit statement that mechanism was not established and why]

Q2 — HOW SIMILAR IS THEIR SITUATION TO OURS?
[2-3 sentences: portability verdict, the 1-2 dimensions that drove the verdict,
any disqualifiers triggered]

Q3 — HOW WOULD THIS SPECIFICALLY HELP US?
[2-3 sentences: target segment, mechanism chain, confidence level]
[If skipped: "Q3 skipped — Q2 returned Not Portable. See reframe below."]

────────────────────────────────────────────────────────────────
RECOMMENDATION: [BUILD / INVESTIGATE FIRST / DON'T BUILD — REFRAME / MONITOR]

[3-4 sentences: the specific action, the reason grounded in the three findings,
and the condition under which this recommendation changes]

[If BUILD: what to build, which segment to target first, what metric to move,
what dependency to resolve before building]

[If INVESTIGATE FIRST: specific unknowns, how to resolve each, estimated time,
re-assessment trigger]

[If DON'T BUILD — REFRAME: what the competitor's move signals about the market,
what asymmetric position you could take instead that plays to your moat]

[If MONITOR: specific signals to watch, cadence, re-assessment trigger]

────────────────────────────────────────────────────────────────
KEY UNKNOWNS THAT WOULD CHANGE THIS ASSESSMENT:
1. [specific unknown + what evidence would resolve it]
2. [specific unknown + what evidence would resolve it]
3. [if applicable]

CONFIDENCE SUMMARY:
Q1: [High / Medium / Low] — [one-line basis]
Q2: [High / Medium / Low] — [one-line basis]
Q3: [High / Medium / Low / N/A] — [one-line basis]
Overall: [one line on the weakest link in the chain]
╚══════════════════════════════════════════════════════════════╝
```

---

## Recommendation Type Guide

**BUILD**
Use when: Q1 Confirmed, Q2 Portable, Q3 mechanism Medium+ confidence.
Include: Segment to target first, metric to move, dependencies to resolve, scope estimate.
Don't use if: Any finding is Low confidence without an explicit mitigation.

**INVESTIGATE FIRST**
Use when: Any finding is Low confidence, portability is Partial, or mechanism has
unresolved dependencies.
Include: The exact 2-3 unknowns blocking confidence, the fastest path to resolving
each, and a specific re-assessment trigger (e.g., "after 5 customer interviews on
this problem area").
Don't use as a stall: If investigation will take longer than the decision timeline,
name that tension explicitly.

**DON'T BUILD — REFRAME**
Use when: Q2 Not Portable (any hard disqualifier triggered).
Include: What market signal the competitor's move contains (even for not-portable moves),
and what asymmetric move is available.
Frame clearly: "This specific feature isn't right for us because [reason]. But the
underlying market signal is [X], and our asymmetric opportunity is [Y]."

**MONITOR**
Use when: Q1 traction not established (Unconfirmed or Unclear).
Include: Specific signals that would upgrade to Probable/Confirmed, monitoring
cadence, and a re-assessment trigger.
Don't use as avoidance: If the decision timeline is urgent, Monitor is not available
as a recommendation. Name the evidence gap and recommend the fastest path to closing it.
