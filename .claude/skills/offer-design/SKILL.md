---
name: offer-design
description: Design a sellable offer: packages, pricing, delivery model, boundaries and a simple sales narrative. Writes artefacts to the active project's outputs directory.
---

# Offer Design

## Goal

Convert the market understanding into an offer people can buy without a lengthy sales cycle.

## Required context

* Read `docs/founder-os/ACTIVE_PROJECT.md` for `<ACTIVE_OUTPUTS>`.
* Ensure market phase artefacts exist in `<ACTIVE_OUTPUTS>` (`pricing.md`, `validation-plan.md`, and ICP derived from `customer.md`).  
  If missing, recommend `/market-map` first, then stop.

## Questions (ask max 6, only if missing)

1. What do you want to sell first: service, product, or hybrid?
2. Delivery time constraint: what’s your “standard” timeline?
3. Your minimum acceptable price for v1 delivery?
4. What you refuse to do (boundaries)?
5. Any proof assets already (case studies, portfolio, testimonials)?
6. Preferred contract style: fixed‑price, day‑rate, retainer?

## Actions

Create or update files in `<ACTIVE_OUTPUTS>`:

* `offer.md`
* `packages.md`
* `delivery.md`
* `guarantee.md`
* `sales-narrative.md`
* `INDEX.md`

### offer.md

Include:

* One‑sentence offer
* Who it’s for / not for
* Core outcomes
* Scope boundaries (explicit)
* Assumptions

### packages.md

Provide three tiers. For each tier include:

* Name
* Price
* Timeline
* What’s included
* What’s excluded
* Ideal buyer scenario

### delivery.md

Include:

* Delivery phases (Discovery → Build → Deploy → Handover)
* What the customer must provide and when
* Communication cadence
* Acceptance criteria

### guarantee.md

Include:

* Guarantee statement (keep realistic)
* Remedy if not satisfied
* What invalidates the guarantee

### sales-narrative.md

Include:

* Elevator pitch (2 sentences)
* 3 common objections + responses
* “Why us” bullets
* The call to action (single next step)

### INDEX.md

Update:

* Current phase: Offer
* Artefacts complete
* Decisions made
* Open questions
* Next command to run: `/stack-plan`

## Gate

State:

* “Offer viability: pass/fail”
* Pass requires:
  - a clear ICP
  - a clear outcome
  - a price that makes sense
  - boundaries that prevent custom chaos
* If fail: name the exact missing decision(s) and stop.
* If pass: “Next command to run: /stack-plan”