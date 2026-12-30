# Foundations

What the project is for and what it takes as given. Every other doc builds on this one, and [authoring.md](authoring.md) says how to write each record.

## Purpose

work-shmirk is a personal tool, shared openly, for running several Claude Code sessions in parallel, one per git worktree. One command creates a branch, a worktree, the user's per-worktree files and symlinks, and a tmux layout with `claude` running in it. Another tears all of that down. Releases ship as a prebuilt Apple silicon binary on GitHub. It is built around the author's workflow; other people are welcome to use it, but their needs don't drive the design.

## Non-goals

- Platforms other than macOS 26 or later on Apple silicon. Earlier macOS versions, Intel Macs, Linux, and Windows get no support effort (see ASM-001).
- Terminals and multiplexers other than tmux. The layout is built only when `$TMUX` is set.
- Agents other than `claude`. The pane launcher starts `claude` and nothing else.
- Managing worktrees `new` didn't create. `remove` and `relink` don't adopt or repair them.
- Being an issue tracker client. work-shmirk formats an issue id from the branch name and hands it to `personal-issues`; it never talks to Linear, Jira, or GitHub.
- Signing or notarizing the released binary. Releases are unsigned, and the checksums file is the integrity check.
- Defending against a hostile worktree or a hostile local environment. The user's shell, environment variables, and the untracked contents of a worktree are trusted (see ASM-006 and ASM-007).

## Objectives

### OBJ-001: A ready worktree from one command

After `work-shmirk new <name>` succeeds, the branch, the worktree, the configured files and symlinks exist, and inside tmux a layout with `claude` running is up, with no further commands.

**Why:** Starting a parallel session has to cost nothing, or the user stops doing it.

### OBJ-002: Clean, complete teardown

`work-shmirk remove` undoes what `new` created (the worktree, the branch when `new` created it, and the symlinks, including the directories made for nested entries) and leaves everything else as it was. A branch that existed before `new -e` checked it out stays.

**Why:** Worktrees are short-lived. A teardown that leaves debris, or takes something it didn't create, makes the user clean up by hand, which defeats cheap worktrees.

### OBJ-003: No secret leaks

A secret work-shmirk hands to `claude` reaches only the `claude` process. Today that is the 1Password service account token.

**Why:** The token grants access to a vault. Anywhere else it lands (process arguments, the tmux environment, logs, the shell the user returns to) widens who can read it.

### OBJ-004: A repository can't configure work-shmirk

Nothing in a repository, tracked or checked out on a branch, can set work-shmirk's configuration on the user's machine.

**Why:** Configuration chooses what is copied, linked, and exported. If a repository could supply it, cloning and running `new` would let the repository's author drive actions on the user's machine.

### OBJ-005: Effects stay inside the worktree and its link directory

Every file and directory work-shmirk creates, replaces, or deletes is inside the worktree or inside the per-worktree link directory configured for it.

**Why:** The configuration holds paths. A typo, or a path that resolves through a symlink to somewhere unexpected, must not turn into writes or deletions elsewhere.

### OBJ-006: Releasing is one merge

Merging a pull request that bumps the version in `Cargo.toml` to `main` publishes a GitHub Release carrying the Apple silicon binary and its checksums, with no other step. A merge that doesn't bump the version publishes nothing.

**Why:** The merge of the version bump is already the review and the approval, so a separate release procedure would add steps without adding a check.

### OBJ-007: A published release comes from checked code and is complete

Every published Release was built from code merged to `main` that passed the checks, and carries both of its assets, the archive and its checksums file, from the moment users can see it.

**Why:** Users download the binary and run it with their own privileges, and the pipeline that builds it holds write access to the repository. A release built from unchecked code, or published half-populated, can't be told from a good one.

## Assumptions

### ASM-001: macOS 26 or later on Apple silicon

```yaml
verification: fixed
```

The tool runs on macOS 26 or later on Apple silicon, where `sh` is a POSIX shell. The pane scripts rely on POSIX `sh` quoting.

**If false:** Nothing breaks on purpose: no other platform is supported, so behavior elsewhere is untested and unsupported.

### ASM-002: tmux 3.x

```yaml
verification: assumed
```

When `$TMUX` is set, the installed tmux supports the pane primitives work-shmirk uses: `split-window -P -F '#{pane_id}'`, `display-message -p`, `respawn-pane -k`, and targeting a pane by its `%id`. Version 3.x is the version it was written against.

**If false:** `new` fails partway through building the tmux layout, after the worktree exists. See ADR-0002.

### ASM-003: `claude` is on `PATH`

```yaml
verification: assumed
```

The `claude` binary is installed and resolvable, or `WORK_SHMIRK_CLAUDE_BIN` names one.

**If false:** The bottom-left pane reports the failure and drops to `$SHELL`. OBJ-001's part about `claude` running isn't met; the worktree itself is fine.

### ASM-004: `personal-issues` is the user's own tool

```yaml
verification: assumed
```

When `personal_issues` is enabled, a `personal-issues` binary exists that accepts `set-current <issue-id>` and reads its backend configuration from `.claude/dev-workflow.local.yaml` in its working directory. It is the author's own tool and is optional.

**If false:** With `personal_issues` enabled, `new` fails: a non-zero exit from `personal-issues` fails the command. With it disabled, nothing changes.

### ASM-005: The `op` CLI is signed in to the user's own account

```yaml
verification: assumed
```

When `claude.op_token_ref` is set, the 1Password `op` CLI is installed and signed in to the user's own account. It is optional.

**If false:** `op read` fails or returns nothing, `claude` isn't started, and the pane drops to `$SHELL`. See INV-006.

### ASM-006: The user's shell environment is trusted

```yaml
verification: assumed
```

Environment variables and rc files in the user's shell are trusted. The `WORK_SHMIRK_{CLAUDE,TMUX,GIT,PERSONAL_ISSUES,OP}_BIN` variables are honored in release builds, because integration tests drive the real binary through them. Whoever can set variables in the user's shell can therefore redirect any subprocess work-shmirk runs.

**If false:** A sourced rc file, a `direnv` `.envrc`, or an untrusted script that sets one of these variables can run an arbitrary binary in place of `git`, `tmux`, `claude`, `personal-issues`, or `op`. Gating the variables to test builds would break the integration tests, so the fix would be a new test seam.

### ASM-007: The untracked contents of a worktree are trusted

```yaml
verification: assumed
```

`remove` and `relink` read configuration from the target worktree's `.work-shmirk/` first and fall back to the main repository's. The user only runs them on worktrees whose untracked contents they trust. INV-001 keeps a repository from supplying that file, so it can only arrive if something writes it into the worktree locally (ADR-0004).

**If false:** A per-worktree `settings.json` can name any existing directory as `symlink_dir`, for example `~`. `relink` then creates `<that directory>/<name>` when it is absent, or, when a real directory of that name exists, replaces the symlinks in it whose names match an entry. `remove` deletes matching symlinks and empty directories under it. INV-003 and INV-004 still hold, so no non-symlink is deleted, but the link directory that OBJ-005 bounds effects to can be one the user never chose. See ADR-0004.

### ASM-008: GitHub supplies the `macos-26` runner and a token that can write

```yaml
verification: assumed
```

The repository is on GitHub, the hosted `macos-26` runner exists, and the repository and organization settings let the release workflow's `GITHUB_TOKEN` be granted `contents: write` for the `publish` job.

**If false:** If the runner is retired, `check` and `build` can't run, so no release is published and every pull request run fails; INV-011, `MACOS_MINIMUM`, and ASM-001 would have to move together. If the token can't write, `publish` fails with a permissions error after the build, and nothing is released. See the README "Releasing" section.
