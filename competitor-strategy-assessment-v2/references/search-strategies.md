# Search Strategies — Query Patterns and Extraction Rules

This file defines how to search for each signal type and what to extract from results.
Query construction matters — vague queries return noise. Follow the patterns here.

---

## §1 — Review Site Traction (G2 / Capterra / TrustRadius)

**What you're trying to establish:** Whether real users mention this feature as a
reason for choosing, staying, or leaving — and whether that signal is growing.

**Query patterns:**
```
"[competitor name]" "[feature keyword]" site:g2.com
"[competitor name]" "[feature keyword]" site:capterra.com
"[competitor name]" reviews "[feature keyword]" 2024 OR 2025
"[competitor name]" "[feature keyword]" "switched from" OR "chose because" OR "love that"
```

**Fetch strategy:** If search returns a G2 profile page, fetch it directly and
scan the review text. Look for reviews from the last 6 months weighted more heavily.

**What to extract:**
- How many reviews mention this specific feature (approximate count)?
- Is it cited as a reason for choosing (positive signal) or a complaint (negative)?
- Is it in 4-5 star reviews (endorsement) or 1-3 star reviews (disappointment)?
- Any direct quotes that describe the specific problem it solves?

**What it does NOT tell you:** Adoption rate, whether reviewers are representative,
or what the competitor paid to promote reviews. G2 skews toward power users and
churned customers. Note the skew when reporting.

**Traction verdict logic:**
- Strong: 5+ reviews mentioning the feature positively, recent (last 6 months)
- Moderate: 2-4 mentions, or older positive mentions
- Weak: 1 mention or only negative/complaint mentions
- No signal: Feature not mentioned in any review

---

## §2 — Job Posting Signals

**What you're trying to establish:** Whether the competitor is scaling resources
in this feature area — a strong organizational conviction signal.

**Query patterns:**
```
"[competitor name]" jobs "[feature area keyword]" site:linkedin.com
"[competitor name]" "[feature area]" engineer OR "product manager" OR "designer" jobs 2024
site:greenhouse.io OR site:lever.co "[competitor name]" "[feature keyword]"
"[competitor name]" careers "[feature area]"
```

**What to extract:**
- How many open roles in this feature area (approximate)?
- What seniority level (IC vs. manager vs. director)?
- When were they posted (timing relative to the feature launch)?
- Are they scaling an existing team or building a new one?

**Interpretation rules:**
- 3+ senior IC or manager roles → strong organizational conviction
- All junior roles → early-stage build, no proven traction yet
- Roles posted 6+ months after feature launch → feature is working, scaling
- No new roles in this area after launch → quiet, possibly struggling

**Traction verdict logic:**
- Strong: 3+ roles, senior, posted post-launch
- Moderate: 1-2 roles or mixed seniority
- Weak: Junior only or pre-launch postings
- No signal: No relevant job postings found

---

## §3 — Pricing and Tier Signals

**What you're trying to establish:** Where the feature sits in their commercial
architecture — which reveals how the competitor values it strategically.

**Query patterns:**
```
"[competitor name]" pricing site:[competitor-domain].com
"[competitor name]" pricing "[feature keyword]"
"[competitor name]" "[feature keyword]" plans OR tiers OR "add-on"
```

**Fetch strategy:** Always fetch their pricing page directly if URL is findable.
Do not rely on search snippets — pricing pages change and snippets lag.

**What to extract:**
- Which tier is this feature gated at? (Starter / Pro / Enterprise / Add-on)
- Is it core or a premium add-on?
- Any evidence of tier changes (cached/archived versions or mentions in reviews/forums)?
- Is the feature listed prominently or buried?

**Interpretation rules:**
- Core product (all tiers): Table stakes or land-and-expand wedge. They believe everyone needs it.
- Top tier only: High-value claim — they're monetizing this specifically
- Add-on: Either early-stage or niche enough they don't want to include it broadly
- Moved downward (higher → lower tier): Either adoption was low at high tier, or competitive pressure
- Moved upward (lower → higher tier): They have monetization confidence

**Traction verdict logic:**
- Strong: Core to main tiers, prominently listed
- Moderate: Available but add-on or secondary
- Weak: Buried, hard to find, or buried in enterprise-only
- No signal: Cannot find on pricing page

---

## §4 — Content and Case Study Investment (Deep mode only)

**What you're trying to establish:** Whether the competitor is investing in
educating the market around this capability — a signal of strategic conviction
and early traction they want to amplify.

**Query patterns:**
```
"[competitor name]" "[feature keyword]" case study OR "customer story"
site:[competitor-domain].com "[feature keyword]" blog OR resources
"[competitor name]" "[feature keyword]" webinar OR whitepaper OR guide 2024 OR 2025
"[competitor name]" "[feature area]" ROI OR "results" OR "saved" customer
```

**What to extract:**
- How many case studies specifically feature this capability?
- What customer outcomes are claimed (with specifics if visible)?
- How recently was content published? (Recency = active investment)
- Is this the lead topic or secondary mention?

**Traction verdict logic:**
- Strong: 3+ case studies naming this feature, published in last 6 months, with specific outcomes
- Moderate: 1-2 case studies, or older content
- Weak: Mentioned in general content but not featured
- No signal: No dedicated content found

---

## §5 — Market and Press Signals (Deep mode only)

**What you're trying to establish:** External validation — whether analysts,
press, or the competitor's own investor narrative references this capability.

**Query patterns:**
```
"[competitor name]" "[feature keyword]" announcement OR "launches" OR "releases" 2024 OR 2025
"[competitor name]" "[feature area]" Gartner OR Forrester OR analyst
"[competitor name]" funding "[feature area]" OR "[feature keyword]"
"[competitor name]" "[feature keyword]" TechCrunch OR VentureBeat OR "[industry publication]"
```

**For public companies — earnings signals:**
```
"[competitor name]" earnings "[feature area]" 2024 OR 2025
"[competitor name]" "[feature keyword]" "investor day" OR "annual report"
```

**What to extract:**
- Any analyst quadrant/wave placement that references this capability?
- Is this in their investor narrative (earnings, funding)?
- Any notable press coverage beyond the launch announcement?
- Date of original announcement vs. now — has coverage continued or dropped off?

**Traction verdict logic:**
- Strong: Analyst placement + investor narrative reference + ongoing press
- Moderate: Launch coverage + one subsequent mention
- Weak: Launch announcement only
- No signal: No external market signals found

---

## §6 — Your Customer Segment Signals (Deep mode only)

**What you're trying to establish:** Whether customers in *your* ICP (not just
the competitor's) experience the underlying problem — independent of the competitor's
solution. This is the most important signal for Q3 and the one most often skipped.

Use the ICP from `[INTAKE]` to construct targeted queries.

**Query patterns (adapt to ICP):**
```
"[ICP role]" "[problem area keyword]" reddit OR community OR forum 2024 OR 2025
"[ICP role]" "[problem area]" "how do you" OR "what do you use" OR "best way to"
"[ICP role]" "[industry]" "[problem keyword]" pain OR frustration OR workflow
"[your product name]" "[problem area]" feature request OR "wish it had" OR "would love"
```

**Also search your own public channels if relevant:**
```
site:[your-community-or-forum-url] "[problem area keyword]"
"[your product name]" "[feature area]" site:reddit.com
```

**What to extract:**
- Do people in your ICP describe this problem unprompted?
- How frequently does it come up (rough volume)?
- What language do they use to describe it?
- Are they asking about the competitor's solution or looking for any solution?

**Critical distinction:** This signal tells you about *your customers' problem intensity*,
not about the competitor's traction. They're different questions. A problem your customers
feel acutely is a build signal even if the competitor's solution isn't working well.

**Traction verdict logic (for problem signal, not competitor signal):**
- Strong: Multiple independent forum/community threads describing this exact problem
- Moderate: Some mentions, problem visible but not prominent
- Weak: Rare mentions, problem exists but low urgency
- No signal: Cannot find evidence your ICP experiences this problem

---

## Cross-Signal Validation Rules

After gathering all signals, apply these before writing `[EVIDENCE BUNDLE]`:

**Convergence check:** If 3+ signals point the same direction, call it Confirmed.
If 2 point one way and 1 contradicts, call it Probable with noted tension.
If signals conflict (e.g., strong reviews but no job postings), name the tension
explicitly — don't average it away.

**Recency weighting:** Signals from the last 6 months outweigh older signals.
A product launched 2 years ago with strong old signals and weak recent signals
may be plateauing. Note the trajectory, not just the current state.

**Anti-patterns to flag:**
- Strong marketing signals + weak review/job signals = hype without traction
- Weak marketing + strong job signals = stealth investment (serious signal)
- Strong reviews + pricing buried in top tier = feature works but limited reach
- All signals positive but from a single source = fragile evidence base

**Confidence ceiling rules:**
- All 6 signals available and converging: can reach Confirmed
- 3-5 signals, converging: can reach Probable
- 1-2 signals only (Quick mode): ceiling is Inferred — label it clearly
- Conflicting signals regardless of volume: ceiling is Probable — name the conflict
