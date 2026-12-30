---
id: ADR-0004
title: "`remove` and `relink` read the worktree's own config before the main repository's"
status: active
provenance: reconstructed
date: 2026-05-21
derives_from: [OBJ-004, INV-001]
---

## Context

Configuration lives in `.work-shmirk/settings.json`. Individual worktrees can differ in what they want linked, for example one worktree exposing symlinked directories that others don't. `remove` and `relink` act on one specific worktree, so they need to know which configuration applies to it.

## Decision

`remove` and `relink` select the configuration directory with `config::select_config_dir`: the target worktree's `.work-shmirk/` when it exists, otherwise the main repository's. When the per-worktree entry exists but isn't a directory (a regular file, a broken symlink), the command aborts instead of falling back, because falling back could act on the wrong symlinks (INV-002). INV-001 applies to whichever file is chosen.

## Alternatives rejected

- Always using the main repository's configuration. Every worktree would share one `symlink_dir` and one `symlink_links`, so a worktree couldn't link something the others don't.

## Tradeoffs and consequences

A worktree's untracked configuration can steer a destructive command, so the user has to trust the untracked contents of any worktree they `remove` or `relink` (ASM-007). Changing where configuration is read from would move this trust boundary.
