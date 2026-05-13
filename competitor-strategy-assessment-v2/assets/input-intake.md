# Intake Template

Run this after context resolution (see `context-resolution.md`).
Part 1 is always asked. Part 2 is conditional — only if context was not
resolved from company-context.md or Claude memory.

---

## Part 1: Always Ask (the request details)

Ask these together in a single message:

1. **What is the competitor and what specific feature or strategy are you evaluating?**
   Be specific enough to search: "Coupa's new AI-powered supplier risk scoring" not
   "Coupa's AI stuff."

2. **What triggered this — and what decision does it need to inform?**
   Trigger options: lost a deal / exec ask / sales escalation / saw it in a demo /
   customer asked why we don't have it.
   Decision options: add to roadmap / reprioritize existing work / handle in sales /
   escalate to leadership.

3. **What's your timeline for this decision?**

---

## Part 2: Ask Only If Context Not Resolved

If company-context.md is filled in OR Claude memory has sufficient context,
skip this section entirely.

If running Part 2, ask in a second message after Part 1:

4. **Who is your primary ICP?**
   Role, seniority, company size/stage, industry, primary use case they buy for.

5. **What is your product's core moat today?**
   What do customers cite as the reason they stay that no competitor fully replicates?

6. **How do you go to market?**
   GTM motion (PLG / sales-led / hybrid), ACV range, primary buyer, typical sales cycle.

7. **How does your brand sit relative to this competitor in your shared market?**
   Same tier? Different tier? How do customers describe the difference?

8. **What's the retention situation in the segment this feature would affect?**
   Growing, stable, or churning? Any known churn drivers?

9. **Has your team explored this problem area before?**
   Prior discovery, shelved prototypes, or a previous build/no-build decision?

At the end of Part 2, offer to save context (see context-resolution.md §Source 3).

---

## Mode Selection

After collecting context, recommend a mode:

**Quick mode** — timeline under 1 week, primarily a sales response question,
feature scope small (<2 sprint weeks if built).

**Deep mode** — engineering resources significant (2+ sprint weeks), displaces
other roadmap items, exec or board pressure attached, PM wants the real answer.

State your recommendation:
> "Based on [timeline / scope / pressure], I'd recommend [mode].
> I'll run [N] signal searches. Proceeding now."

---

## [INTAKE] Output Format

```
[INTAKE]
Context source: company-context.md / memory / intake
Competitor: [name + brief market description]
Feature under review: [specific description]
Trigger: [what caused this]
Decision needed: [what this informs]
Timeline: [when decision is needed]

Product context:
  Product: [name]
  ICP: [role, company size, industry, use case]
  Core moat: [what customers stay for + moat type]
  GTM motion: [PLG/sales-led/hybrid, ACV, buyer, cycle]
  Brand position vs. competitor: [tier / trust type / how customers describe it]
  Retention situation: [overall + churn segment + known drivers]
  Prior decisions relevant to this: [yes + summary, or none]
  Context last updated: [date from file/memory, or "this session"]

Mode: Quick / Deep
```
