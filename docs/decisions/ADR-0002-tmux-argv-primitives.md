---
id: ADR-0002
title: Build the tmux layout with argv primitives and pane ids
status: active
provenance: reconstructed
date: 2026-05-24
derives_from: [OBJ-001, INV-007, ASM-002]
---

## Context

`new` has to land the user in a tmux layout whose panes are rooted in the new worktree. The first design composed shell strings and typed them into panes with `send-keys`, so the worktree path and other values passed through a shell that interpreted them.

## Decision

Panes are created with `split-window -c <dir> -- sh -c '<script>'`, and the pane work-shmirk was invoked from is replaced with `respawn-pane -k -c <dir> -- sh -c '<script>'`. The worktree path is an argv element and never reaches a shell. Each split captures its pane id with `-P -F '#{pane_id}'`, the starting pane's id is captured with `display-message -p '#{pane_id}'` before the first split, and later `respawn-pane -t` and `select-pane -t` calls use those ids. The respawned pane runs a fresh `$SHELL`, expanded from the tmux session environment when the pane starts rather than hardcoded, so the user gets their configured shell.

## Alternatives rejected

- `send-keys` of shell strings, as before. Values traversed a shell, which needs escaping everywhere and is a shell-injection risk, and it needs `cd` keystrokes that pollute shell history.
- Layout-relative targets such as `-t right` or `-t top-left`. They silently hit the wrong pane on default tmux configurations.

## Tradeoffs and consequences

`respawn-pane -k` discards the original pane's scrollback, so whatever was above the `work-shmirk new` invocation is gone. The new shell doesn't inherit the original shell's in-process changes, such as an `export FOO=...` or `OLDPWD` from earlier `cd`s; it gets tmux's session environment, subject to `update-environment`. Both are accepted for a clean shell history with no `cd` typed into it. Because only a few values still go into scripts, they need POSIX single-quoting (INV-007), and the worktree-name validator in `cli.rs` became defense-in-depth rather than load-bearing. This rests on ASM-002.
