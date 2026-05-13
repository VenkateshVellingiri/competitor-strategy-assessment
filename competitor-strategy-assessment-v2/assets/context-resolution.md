# Context Resolution Instructions

How to find, validate, and apply company context before running intake.
This runs at the start of Phase 0, before any intake questions are asked.

---

## Priority Order

Resolve company context in this order. Stop at the first source that provides
a complete or partial answer. Document which source was used in `[INTAKE]`.

### Source 1: company-context.md (highest priority)

Check if `assets/company-context.md` exists and has been filled in.

**It is filled in if:** `company_name`, `product_name`, `icp_role`, `primary_moat`,
and `gtm_motion` fields all contain non-empty, non-placeholder values.

**If filled in:**
- Load all fields
- Map them to the intake schema (see mapping table below)
- Skip Part 2 of the intake entirely
- Open with: *"I have your product context on file for [product_name]. Starting
  the assessment — I just need a few details about this specific request."*
- Then ask only Part 1 intake questions (competitor, feature, trigger, decision, timeline)

**If partially filled in (some fields empty):**
- Load what exists
- Note the gaps
- Ask only the missing fields in Part 2, not all of them
- Example: *"I have most of your product context. I'm missing your retention
  situation — can you give me a quick read on that?"*

**If not filled in (empty or placeholder values):**
- Proceed to Source 2

---

### Source 2: Claude memory (second priority)

Check if company/product context exists in memory from prior conversations.

Look for any of these signals in memory:
- Product name, company name, or product description
- ICP description or target customer segment
- Core moat or competitive positioning
- GTM motion or ACV range
- Churn or retention context

**If memory contains sufficient context** (at minimum: product, ICP, moat, GTM):
- Use it to pre-populate the intake context
- Open with: *"Based on our prior conversations, I have context about [product].
  Let me confirm a few things are still current before we start."*
- Ask 2-3 quick confirmation questions for the most change-prone fields:
  - "Is your ICP still [X]?"
  - "Any changes to how you position against [competitor] since we last worked on this?"
  - "Retention situation still [X]?"
- If confirmed, treat as equivalent to Source 1. Skip Part 2.
- If things have changed, update accordingly and note the delta.

**If memory contains partial context:**
- Use what exists, flag what's missing
- Ask only the missing fields

**If memory has no relevant context:**
- Proceed to Source 3

---

### Source 3: Full intake (last resort)

If neither source provides context, run the full intake including Part 2.

At the end of Part 2, offer to save the context for future use:

> *"I can save your product context so you don't have to repeat this next time.
> Two options:*
> *1. I'll remember it for our future conversations (works for you personally)*
> *2. You can fill in `assets/company-context.md` in the skill folder — then
>    anyone on your team who installs the skill will have it automatically*
>
> *Want me to do option 1, tell you how to do option 2, or both?"*

If user chooses option 1: use the `memory_user_edits` tool to store the context
fields in a structured, retrievable format (see memory format below).

If user chooses option 2: walk them through filling in `company-context.md`.

---

## Field Mapping: company-context.md → [INTAKE] schema

| company-context.md field | [INTAKE] field |
|---|---|
| `icp_role` + `icp_company_size` + `icp_industry` + `icp_primary_use_case` | `ICP` |
| `primary_moat` + `moat_type` | `Core moat` |
| `gtm_motion` + `acv_range` + `primary_buyer` + `sales_cycle_length` | `GTM motion` |
| `market_tier` + `brand_perception` + `trust_type` | `Brand position vs. competitor` |
| `overall_retention` + `key_churn_segment` + `known_churn_drivers` | `Retention situation` |
| `prior_decision_N` entries | `Prior exploration` |

---

## Memory Storage Format

When saving context to Claude memory, store as a single structured block
(not scattered individual facts) so it's retrievable as a unit:

```
Product context for competitor assessments:
  Product: [product_name] by [company_name]
  Description: [product_description]
  ICP: [icp_role] at [icp_company_size] companies in [icp_industry],
       buying to [icp_primary_use_case]
  Core moat: [primary_moat] (type: [moat_type])
  GTM: [gtm_motion], ACV [acv_range], buyer is [primary_buyer],
       cycle [sales_cycle_length]
  Brand: [market_tier] tier, [trust_type], perceived as [brand_perception]
  Retention: [overall_retention], churn risk in [key_churn_segment],
             drivers: [known_churn_drivers]
  Win/loss: win on [how_you_win]; lose on [how_you_lose]
  Key competitors: [primary_competitors]
  Last updated: [date]
```

---

## Staleness Detection

Context goes stale. Apply these checks when loading from either source:

**Always ask if it's been >3 months since last update** (check `last_updated`
in company-context.md, or the timestamp of when memory was stored):
> *"My context for [product] is from [date]. Anything material changed in
>  your ICP, moat, or competitive positioning since then?"*

**Always ask when the competitor is one listed in `primary_competitors`:**
The competitive landscape for primary competitors changes fast. Confirm:
> *"You've faced [competitor] before. Any changes in how that matchup plays
>  out since [last update] that I should factor in?"*

**Prior decisions are especially important:** If the feature under assessment
matches a `prior_decision_N` entry, surface it immediately:
> *"Heads up — I see you previously [built/declined/deferred] something similar
>  from [competitor] in [date] because [rationale]. Is that still the right
>  prior, or has the context changed enough to re-examine it?"*

This prevents the skill from running a full assessment on a decision that's
already been made — which is the most expensive way to waste everyone's time.

---

## What to Do When Context Contradicts

If the company-context.md file says one thing and Claude memory says another
(e.g., the ICP changed but the file wasn't updated), flag it explicitly:

> *"I'm seeing a conflict: the context file says [X], but from our prior
>  conversations I have [Y]. Which is current?"*

Always defer to the more recent source after confirming with the user.
Never silently pick one and proceed — context mismatches in Q2 and Q3 produce
wrong portability scores.
