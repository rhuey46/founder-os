---
name: stack-plan
description: Plan the build stack and hosting: architecture, hosting choices, tools, security basics and deployment plan. Writes artefacts to the active project's outputs directory.
---

# Stack Plan

## Goal

Create a pragmatic build and hosting plan that supports the offer without over‑engineering.

## Required context

* Read `docs/founder-os/ACTIVE_PROJECT.md` for `<ACTIVE_OUTPUTS>`.
* Ensure offer artefacts exist in `<ACTIVE_OUTPUTS>` (`offer.md`, `packages.md`, `delivery.md`).  
  If missing, recommend `/offer-design` first, then stop.

## Questions (ask max 6, only if missing)

1. What are we building first: marketing site only, web app, automation, or all?
2. Auth needed? (yes/no; if yes: who are users?)
3. Data storage needed? (what kind: simple forms, files, relational data)
4. Integrations needed? (email, CRM, Google, Slack, accounting, etc.)
5. Compliance expectations? (basic GDPR hygiene vs heavier requirements)
6. Your preferred dev approach: “fast + hosted” or “more control”?

## Actions

Create or update files in `<ACTIVE_OUTPUTS>`:

* `stack.md`
* `architecture.md`
* `hosting.md`
* `tools.md`
* `deployment-plan.md`
* `INDEX.md`

### stack.md

Choose defaults (override only with reason). For each component include why chosen + tradeoffs.

### architecture.md

Include:

* High‑level diagram in text (components + data flow)
* Primary entities (users, projects, leads, etc.)
* Key risks and mitigations
* MVP scope vs later scope

### hosting.md

Include:

* Recommended hosting option(s)
* Environment setup: dev/stage/prod
* Domains and DNS notes
* Backups and secrets management (basic)

### tools.md

Include:

* Dev tooling (repo, CI, testing baseline)
* Ops tooling (monitoring, error tracking)
* Content tooling (CMS or simple edits)

### deployment-plan.md

Include:

* Step‑by‑step deploy checklist
* Rollback plan
* “Definition of done” for v1

### INDEX.md

Update:

* Current phase: Stack
* Artefacts complete
* Decisions made
* Open questions
* Next command to run: `/website-plan`

## Gate

State:

* “Build feasibility: pass/fail”
* Pass requires:
  - stack chosen with rationale
  - hosting path clear
  - MVP scope achievable within offer timeline
* If fail: specify what must change (scope, stack or delivery) and stop.
* If pass: “Next command to run: /website-plan”