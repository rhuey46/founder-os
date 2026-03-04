---
name: founder-switch
description: Switch the active Founder-OS project by selecting an existing project folder.
---

# Founder Switch Project

## Goal

Switch the active project pointer to a different existing project.

## Actions

1. List folders under `docs/founder-os/projects/`.
2. Ask the user to choose one if more than one exists.
3. Set `docs/founder-os/ACTIVE_PROJECT.md` to the selected project.
4. Ensure outputs folder exists.

## Output format

Rewrite `docs/founder-os/ACTIVE_PROJECT.md` with:

* Project name (from the project README if present, else use slug)
* Project slug
* Outputs path

## Gate

Confirm:

* Active project slug
* Outputs path

Next command:

* `/founder-os`