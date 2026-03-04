---
name: founder-start
description: Turn a vague business idea into a clear problem, customer and value proposition for the active project. Writes artefacts to the active project's outputs directory.
---

# Founder Start

## Goal

Produce a concrete starting point for a business build.

## Required context

* Read `docs/founder-os/ACTIVE_PROJECT.md` to determine the active project.  
* If the file is missing or malformed, stop and recommend `/founder-new`.  
* Use the `Outputs:` path from the file as `<ACTIVE_OUTPUTS>`.

## Inputs

If not already known, ask up to 6 questions:

1. What are you building (one sentence)?
2. Who is it for (role + type of company/person)?
3. What painful problem does it solve?
4. What outcome do they get (measurable if possible)?
5. What’s the first sellable version you can ship in 14 days?
6. What’s your proposed price range or business model?

If the user provides partial answers, proceed without re‑asking everything.

## Actions

1. Read any existing artefacts in `<ACTIVE_OUTPUTS>` if present.  
2. Create or update these files in `<ACTIVE_OUTPUTS>`:
   - `idea.md`
   - `problem.md`
   - `customer.md`
   - `value-proposition.md`
   - `INDEX.md`
3. Write in a tight format:
   - Headings
   - Bullet points where appropriate
   - Decisions explicit
   - Assumptions labelled

### idea.md

Include:

* Name
* One‑liner
* What we’re building (scope)
* What we are not building (boundaries)
* Success criteria for v1

### problem.md

Include:

* Problem statement
* Current alternatives
* Why now
* Evidence we have vs need

### customer.md

Include:

* ICP draft (role, company size, sector)
* Buying trigger
* Where they hang out (channels)

### value-proposition.md

Include:

* Primary promise
* 3 supporting benefits
* Proof plan (how we’ll prove it)

### INDEX.md

Update to include:

* Current phase: Idea
* Artefacts complete: list new files
* Decisions made: 3–7 bullets summarising key decisions
* Open questions: bullets with outstanding unknowns
* Next command to run: `/market-map`

## Gate

At the end, include:

* “Ready for market mapping?” (yes/no with reason)
* If yes: `Next command to run: /market-map`  
* If no: specify what’s missing and remain in this phase