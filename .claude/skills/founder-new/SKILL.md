---
name: founder-new
description: Create a new Founder-OS project workspace, set it as active and scaffold baseline artefacts.
---

# Founder New Project

## Goal

Create a new project workspace for a business build and make it the active project.

## Questions (ask max 3)

1. Project name (human readable)
2. Short description (one sentence)
3. Preferred slug (optional). If not provided, create one by:
   - convert to lowercase
   - replace spaces with hyphens
   - remove punctuation

## Actions

1. Determine project slug.
2. Create folder structure:
   - `docs/founder-os/projects/<slug>/`
   - `docs/founder-os/projects/<slug>/outputs/`
3. Write or update the active project pointer:
   - `docs/founder-os/ACTIVE_PROJECT.md`
4. Create baseline files if missing:
   - `docs/founder-os/projects/<slug>/README.md`
   - `docs/founder-os/projects/<slug>/outputs/INDEX.md`

## Output formats

### docs/founder-os/ACTIVE_PROJECT.md

Must contain exactly:

* Project name
* Project slug
* Outputs path

Example:

```
Project: Rapid AI Dev Agency
Slug: rapid-ai-dev-agency
Outputs: docs/founder-os/projects/rapid-ai-dev-agency/outputs/
```

### docs/founder-os/projects/<slug>/README.md

Include:

* Project name
* One‑line description
* Created date
* Notes (blank section)

### outputs/INDEX.md

Use this template:

```
# Founder-OS Index

Project: <project name>
Slug: <slug>

Current phase: Not started

Artefacts complete:
- (none)

Decisions made:
- (none)

Open questions:
- (none)

Next command to run:
- /founder-start
```

## Gate

At the end:

* Confirm the active project path.  
* Tell the user: “Next command to run: /founder-start”.