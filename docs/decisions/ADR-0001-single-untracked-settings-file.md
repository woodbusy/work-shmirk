---
id: ADR-0001
title: One untracked settings file, no committed defaults
status: active
provenance: reconstructed
date: 2026-11-07
derives_from: [OBJ-004]
---

## Context

work-shmirk's configuration decides what is copied, linked, and exported (OBJ-004). It used to be a `settings.json`, which could be committed, merged with an untracked `settings.local.json`. A committed file reaches the machine of anyone who clones the repository. work-shmirk is for individual use.

## Decision

Configuration is a single `.work-shmirk/settings.json` that git must not track. There is no committed-defaults layer and no merge. INV-001 states the rule. A leftover `settings.local.json` is an error, not silently ignored, so its contents aren't dropped without notice. The file may be a symlink to a file outside the repository, such as one in a dotfiles repository.

## Alternatives rejected

- A committed `settings.json` merged with an untracked `settings.local.json` (the earlier design). A repository could configure work-shmirk on the user's machine, and nobody needs shared defaults for a personal tool.

## Tradeoffs and consequences

Each clone needs its own settings file, or a symlink to a shared one. A tracked settings file stops work-shmirk outright instead of degrading. Adding a second settings source later, such as a committed one, would reopen this decision.
