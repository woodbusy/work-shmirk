---
id: ADR-0003
title: "`new` prints the worktree path and the user's shell does the cd"
status: active
provenance: reconstructed
date: 2026-05-25
derives_from: [OBJ-001, INV-008]
---

## Context

Outside tmux, `new` used to run `claude` inline and then `exec $SHELL` in the new worktree. A child process can't change its parent shell's directory, so landing the user in the worktree meant taking over the terminal.

## Decision

`new` prints the new worktree's absolute path to stdout and exits, with all status messages on stderr (INV-008). A shell function in the user's rc file, shown in the README, captures the path and runs `cd`. Inside tmux the layout is set up as ADR-0002 describes.

## Alternatives rejected

- Running `claude` inline and `exec`ing `$SHELL` from the non-tmux path. It needed a test seam (`WORK_SHMIRK_NO_EXEC`) and a `SHELL` dependency, and it did the shell's job inside the binary.

## Tradeoffs and consequences

The user has to add the wrapper function to their shell. Without it `new` still works but leaves the shell where it was. Anything else written to stdout breaks the wrapper, which is why INV-008 is a hard rule.
