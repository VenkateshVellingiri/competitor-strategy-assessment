# Research Agent — Parallel Search Deployment

Use this when the PM wants faster research (all signals gathered simultaneously
rather than sequentially). Deploy as a Claude-powered React artifact using the
Anthropic API.

---

## When to Deploy

Offer the research agent when:
- Deep mode is selected AND the PM mentions time pressure
- The PM asks "can you do this faster?"
- You have 5+ signal types to search

Do not deploy for Quick mode — sequential search is fast enough.

---

## How to Deploy

Tell the PM:
> "I'll launch a research agent that runs all searches in parallel. It will take
> 60-90 seconds and return a structured evidence bundle. Launching now."

Then create a React artifact using the Anthropic API with the following structure:

---

## Artifact Specification

Build a React component that:

1. **Accepts as props (or hardcodes from context):**
   - `competitorName` — string
   - `featureDescription` — string
   - `icpDescription` — string (from intake)
   - `mode` — "quick" | "deep"

2. **On mount, calls the Anthropic API** with a research orchestration prompt
   (see prompt template below) that instructs the sub-agent to:
   - Construct and run all relevant searches (3 for Quick, 6 for Deep)
   - Extract structured findings from each
   - Return a JSON evidence bundle

3. **Shows a live progress UI** while running:
   - List of signal types being gathered
   - Live status: Searching → Extracting → Complete per signal
   - Estimated time remaining

4. **On completion, renders the evidence bundle** as:
   - A scannable card per signal (verdict badge + finding + source link)
   - Overall evidence quality rating
   - A "Copy evidence bundle" button that copies the `[EVIDENCE BUNDLE]` format

5. **Handles errors gracefully:**
   - If a signal search fails, show "No signal found" with the search attempted
   - Never block the overall bundle on a single failed search

---

## Research Orchestration Prompt Template

Use this as the system + user prompt in the API call:

```javascript
const systemPrompt = `You are a competitive intelligence research agent. 
Your job is to search for specific signals about a competitor's feature traction 
and return structured JSON findings. Be precise, cite sources, and be explicit 
about confidence. Never invent signals that don't exist in search results.`;

const userPrompt = `Research the following competitor feature and return a JSON 
evidence bundle.

Competitor: ${competitorName}
Feature under review: ${featureDescription}
PM's ICP for context: ${icpDescription}
Mode: ${mode} (${mode === 'quick' ? 'run signals 1-3 only' : 'run all 6 signals'})

For each signal, run appropriate searches, extract findings, and return this JSON:

{
  "generated_at": "[timestamp]",
  "competitor": "[name]",
  "feature": "[description]",
  "signals": {
    "review_traction": {
      "verdict": "Strong | Moderate | Weak | No signal",
      "finding": "[2-3 sentence summary of what you found]",
      "sources": ["[url1]", "[url2]"],
      "confidence": "Confirmed | Probable | Inferred | Speculative"
    },
    "job_postings": { ... same structure ... },
    "pricing_tier": { ... same structure ... },
    "content_case_studies": { ... same structure ... },  // deep only
    "market_press": { ... same structure ... },          // deep only  
    "customer_segment": { ... same structure ... }       // deep only
  },
  "overall_evidence_quality": "Strong | Moderate | Thin | Insufficient",
  "convergence_notes": "[Any signal conflicts or notable patterns]",
  "key_gaps": ["[what couldn't be found that would improve confidence]"]
}

Return ONLY valid JSON. No markdown, no preamble.`;
```

---

## Rendering the Evidence Bundle

After receiving the JSON response, render each signal as a card:

```
┌─────────────────────────────────────────────────┐
│ 📊 Review Traction          [STRONG] ✓           │
│ Coupa's supplier risk scoring appears in 12      │
│ G2 reviews from Q3-Q4 2024, consistently cited  │
│ as a reason mid-market procurement teams chose   │
│ Coupa over competitors. No negative mentions.    │
│ Sources: g2.com/coupa ↗                         │
└─────────────────────────────────────────────────┘
```

Use color coding:
- Strong: Green border
- Moderate: Yellow border  
- Weak: Orange border
- No signal: Gray border

Show overall quality badge prominently at top.

---

## Passing Results Back to Analysis

After the artifact renders, instruct the PM:
> "Here's what I found. Does anything here conflict with what you know?
> Click 'Copy evidence bundle' and paste it back here, and I'll proceed
> with the analysis."

This creates a human review checkpoint before analysis begins — the PM can
correct any misidentified signals before they feed into Q1.

---

## Fallback

If the API artifact cannot be deployed (no artifact support, API unavailable),
fall back to sequential web_search with this note to the PM:
> "Running searches sequentially — this will take a few minutes."
Then follow `references/search-strategies.md` for each signal type inline.
