# Company Context
# Fill this in once. The skill reads it on every invocation.
# Fields map directly to Q2 portability scoring and Q3 mechanism mapping.
# Be specific — vague entries produce vague analysis.
# Lines starting with # are comments and are ignored.

---

## Identity

company_name: ""
# Your company's name as it appears in the market.

product_name: ""
# The specific product this skill will be used to assess competitors against.
# If you have multiple products, create a separate context file per product.

product_description: ""
# One sentence: what does this product do and for whom?
# Example: "Procurement automation platform for mid-market operations teams."


---

## ICP (Ideal Customer Profile)

icp_role: ""
# Primary buyer/user role. Be specific.
# Example: "VP of Procurement or Senior Procurement Manager"

icp_company_size: ""
# ARR range, employee count, or funding stage.
# Example: "500–5000 employees, Series B through pre-IPO"

icp_industry: ""
# Primary industries you sell into, in priority order.
# Example: "Manufacturing, logistics, professional services"

icp_primary_use_case: ""
# The specific job your ICP buys the product to do.
# Example: "Consolidate tail spend and reduce maverick purchasing across business units"

icp_secondary_use_case: ""
# Optional. A second common use case, if relevant.


---

## Core Moat

primary_moat: ""
# What do customers cite as the reason they stay that no competitor fully replicates?
# This is what your product does better than anyone else — not a feature list, but
# the structural advantage that makes switching costly or unattractive.
# Example: "Deepest ERP integration coverage (SAP, Oracle, Workday) with pre-built
# connectors that competitors charge extra for or can't match at enterprise scale."

moat_type: ""
# Choose one: data_network_effects / workflow_lock_in / ecosystem / brand /
# switching_costs / technical_differentiation / category_leadership
# Example: "workflow_lock_in"

secondary_moat: ""
# Optional. A secondary advantage worth noting in competitive analysis.


---

## GTM Motion

gtm_motion: ""
# Choose one or describe: PLG / sales_led / channel / hybrid
# Example: "Sales-led, with a light PLG onboarding path for SMB"

acv_range: ""
# Average contract value range.
# Example: "$45K–$180K ARR"

primary_buyer: ""
# Who signs the contract (may differ from primary user).
# Example: "CPO or CFO at enterprise, VP Procurement at mid-market"

sales_cycle_length: ""
# Typical time from first contact to close.
# Example: "4–9 months enterprise, 6–10 weeks mid-market"

primary_distribution: ""
# How deals primarily originate.
# Example: "Outbound SDR + partner referrals. Inbound ~20% of pipeline."


---

## Brand Position

market_tier: ""
# How customers perceive you relative to the market.
# Options: premium / mid_market / value / challenger / category_leader / niche
# Example: "challenger"

brand_perception: ""
# How customers describe you vs. competitors in their own words (from win/loss, NPS, etc.)
# Example: "Easier to implement than SAP Ariba, more enterprise-grade than Zip or Coupa
# for complex approval workflows. Seen as the 'modern but serious' option."

trust_type: ""
# What kind of trust have you built with buyers?
# Options: innovation_trust / reliability_trust / price_trust / category_leadership_trust
# Example: "reliability_trust — customers cite stability and support quality"


---

## Current Retention Situation

overall_retention: ""
# NRR or GRR range, or qualitative: strong / stable / challenged
# Example: "NRR ~108%, GRR ~91%"

key_churn_segment: ""
# Which customer segment has the most churn risk, if any?
# Example: "Sub-200 employee accounts that don't reach full workflow adoption in 90 days"

known_churn_drivers: ""
# Top 2-3 reasons customers leave or don't renew, from exit interviews or CS data.
# Example: "1) Implementation complexity for companies without dedicated ops staff
#           2) ERP sync issues with older Oracle versions
#           3) Stakeholder turnover — champion leaves, new buyer re-evaluates"

strong_retention_segment: ""
# Which segment retains best, and why?
# Example: "Manufacturing companies 1000+ employees with dedicated procurement ops team.
# Deep workflow adoption, high switching cost, strong ROI story."


---

## Competitive Context

primary_competitors: ""
# List your main competitors in priority order (most frequently encountered first).
# Example: "Coupa, SAP Ariba, Ivalua, GEP SMART, Zip"

how_you_win: ""
# Top 2-3 reasons you win competitive deals.
# Example: "1) Implementation speed (90 days vs. 6-12 months for Ariba)
#           2) Modern UX that procurement teams actually adopt
#           3) Pricing flexibility — modular vs. suite bundling"

how_you_lose: ""
# Top 2-3 reasons you lose competitive deals.
# Example: "1) Brand recognition — procurement committees prefer 'safe' Coupa/Ariba
#           2) Missing advanced sourcing/auction features for complex categories
#           3) Lack of native AP automation (required by some CFO buyers)"


---

## Prior Competitive Decisions

# Use this section to record past build/no-build decisions on competitive features.
# The skill will reference these to avoid re-litigating closed decisions.
# Format: one entry per decision. Add more as needed.

prior_decision_1:
  feature: ""
  competitor: ""
  decision: ""   # built / declined / deferred / investigating
  rationale: ""
  date: ""

prior_decision_2:
  feature: ""
  competitor: ""
  decision: ""
  rationale: ""
  date: ""

# Add prior_decision_3, prior_decision_4 etc. as needed.


---

## Context File Metadata

version: "1.0"
last_updated: ""
# Date this file was last reviewed/updated. Example: "2025-05"
maintained_by: ""
# Who owns keeping this current. Example: "Venkat, Head of Product"
