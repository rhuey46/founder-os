---
name: market-map
description: Map the market for the active project: competitors, alternatives, ICP, pricing anchors and a validation plan. Writes artefacts to the active project's outputs directory.
---

# Market Map

## Goal

Turn the idea into a clear market picture and a concrete validation plan.

## Required context

* Read `docs/founder-os/ACTIVE_PROJECT.md` and use the `Outputs:` path as `<ACTIVE_OUTPUTS>`.
* Ensure idea‑phase files exist in `<ACTIVE_OUTPUTS>` (`idea.md`, `problem.md`, `customer.md`, `value-proposition.md`).  
  If missing, recommend `/founder-start` first, then stop.

## Questions (ask max 5, only if missing)

1. Geography: local only or broader?
2. Customer type: B2B, B2C, or both?
3. Primary buying role (founder, ops lead, IT, etc.)?
4. Price sensitivity: low / medium / high?
5. Any known competitors or “similar tools/services”?

## Actions

Create or update files in `<ACTIVE_OUTPUTS>`:

* `market.md`
* `competitors.md`
* `pricing.md`
* `validation-plan.md`
* `INDEX.md`

### market.md

Include:

* Market category (plain English)
* Customer segments (3–5)
* “Why now” drivers
* Risks (market, timing, adoption)

### competitors.md

Include three buckets:

* Direct competitors
* Indirect alternatives (DIY, agencies, no‑code, spreadsheets, etc.)
* Status quo (“do nothing”)

For each competitor/alternative include:

* What they offer
* Typical price signal (even if rough)
* Strengths / weaknesses

### pricing.md

Include:

* Pricing anchors (3+ reference points)
* Suggested starting range for your offer (with rationale)
* Notes on how customers think about ROI

### validation-plan.md

Include:

* Hypotheses to test (3–6)
* Cheapest tests (interviews, landing page, outreach, pilots)
* Success criteria for validation (numbers if possible)
* Timeline: 7‑day validation sprint

### INDEX.md

Update:

* Current phase: Market
* Artefacts complete: list new files
* Decisions made: 3–7 bullets
* Open questions: bullets
* Next command to run: `/offer-design`

## Gate

State:

* “Market clarity: pass/fail” with reason
* If fail: specify exactly what to learn next and recommend repeating `/market-map` after doing that learning
* If pass: “Next command to run: /offer-design”