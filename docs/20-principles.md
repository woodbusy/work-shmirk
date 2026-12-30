# Invariants

The rules that the design and the code follow.

## Invariants

### INV-001: Settings are never loaded when git tracks them

```yaml
paths: [src/config.rs, src/worktree.rs, src/removal.rs, src/relink.rs]
serves: [OBJ-004]
enforced_by: [tests/settings_must_be_untracked.rs]
```

work-shmirk MUST refuse to load `.work-shmirk/settings.json` when the repository's git index tracks it, whether it is named directly or reached through a symlink, and MUST NOT merge it with any other settings file.

**Why:** A tracked file arrives with a clone or a checked-out branch, so loading it would let a repository configure work-shmirk on the user's machine. Both the path as named (with `.work-shmirk`'s parent resolved) and the fully symlink-resolved path are checked, so neither a tracked symlink nor a `.work-shmirk` symlink into a tracked directory bypasses it. A resolved path outside the repository isn't checked, which lets the user symlink to a dotfiles repository. Because settings are untracked, a repository also can't choose which 1Password item is exported (OBJ-003). See ADR-0001.

### INV-002: Configuration is checked before the first side effect

```yaml
paths: [src/worktree.rs, src/removal.rs, src/relink.rs, src/config.rs, src/symlinks.rs]
serves: [OBJ-002, OBJ-005]
enforced_by: [tests/settings_must_be_untracked.rs, tests/remove_rejects_non_dir_target_cfg.rs, tests/relink_rejects_unsafe_paths.rs, tests/invalid_name_rejected.rs, tests/new_tmux_flow.rs]
```

`new` and `remove` MUST finish loading and checking their configuration (INV-001, the `op_token_ref` format, and for `remove` that a per-worktree `.work-shmirk` entry is a directory) before they create or remove anything, and `relink` MUST validate every entry before it writes any link.

**Why:** A command that fails partway through leaves a worktree, a branch, or a link directory in a state the user has to repair by hand (OBJ-002). `remove` in particular must not fall back to the main repository's configuration when the per-worktree entry is unusable, because that could act on the wrong symlinks. This rule stops short of `new` checking containment up front; INV-003 is checked as `new` goes.

### INV-003: Configured paths stay inside the worktree and the link directory

```yaml
paths: [src/config.rs, src/copyfiles.rs, src/symlinks.rs, src/removal.rs, src/relink.rs]
serves: [OBJ-005]
enforced_by: [tests/path_traversal_rejected.rs, tests/relink_rejects_unsafe_paths.rs]
```

`copy_files` destinations MUST stay inside the worktree, and `symlink_links` entries MUST stay inside both the configured `symlink_dir` and the worktree. `new`, `remove`, and `relink` all MUST apply this before they act on a path, including `remove` before it deletes a symlink candidate.

**Why:** Paths come from configuration, and a `..` or an absolute path would aim a write or a deletion at an arbitrary place. This is lexical; INV-005 backs it with filesystem checks.

### INV-004: Only symlinks and empty directories are ever deleted

```yaml
paths: [src/symlinks.rs, src/removal.rs, src/relink.rs]
serves: [OBJ-002, OBJ-005]
enforced_by: [tests/remove_tears_down.rs, tests/relink_rejects_unsafe_paths.rs]
```

`remove` MUST delete only symlinks and empty real directories, non-recursively and deepest first, and `relink` MUST replace only an absent destination or a symlink, never a regular file or directory.

**Why:** This guards against a mistaken `symlink_links` entry, and bounds the damage of a bad one, by making it unable to destroy data; it is not a defence against a hostile worktree (see Non-goals). A link directory that is itself a symlink is unlinked without touching its target. `relink` replaces a symlink with `remove_file` then `symlink`, which isn't atomic; that is accepted. An entry whose destination holds something else is skipped and reported, not forced.

### INV-005: Link directory writes never go through a symlink

```yaml
paths: [src/symlinks.rs]
serves: [OBJ-005]
enforced_by: [tests/relink_rejects_unsafe_paths.rs, tests/nested_symlinks.rs, tests/remove_tears_down.rs]
```

`new`, `remove`, and `relink` MUST NOT follow a symlink while creating, replacing, or deleting an entry in the per-worktree link directory, and `relink` MUST abort when the canonical link directory and the canonical worktree are equal or one contains the other.

**Why:** INV-003 is lexical, so a symlink at the link directory or at an intermediate component could redirect a write outside it. Each component is verified (with `symlink_metadata`) to be a real directory before the next is created or entered, a link directory that is a symlink or a non-directory aborts the run, and an entry with such a component is skipped. The overlap check matters because a `symlink_dir` such as the main repository root, where worktrees live, would make destinations land in the worktree and replace a real symlink there.

### INV-006: The 1Password token reaches only the claude process

```yaml
paths: [src/tmux.rs, src/config.rs, src/worktree.rs]
serves: [OBJ-003]
enforced_by: [tests/new_tmux_flow.rs, src/tmux.rs]
```

The service account token MUST NOT pass through the work-shmirk process, tmux argv, the tmux session or global environment, logs, or stdout. The bottom-left pane's own script MUST read it with `op read` and export it as `OP_SERVICE_ACCOUNT_TOKEN` for the `claude` process only, MUST unset it when `claude` exits, and MUST NOT start `claude` when the read fails or returns nothing.

**Why:** Each place excluded here is somewhere a second reader could see the secret. Only the reference and the `op` path are interpolated into the script, both POSIX-single-quoted (INV-007), and the reference is validated (`op://` prefix, no control characters) before any worktree is created. `op read` runs with any inherited `OP_SERVICE_ACCOUNT_TOKEN` unset so it uses the user's own 1Password session rather than a stray token in the environment. Failing closed keeps `claude` from running with the wrong credentials.

### INV-007: Pane scripts never interpolate the worktree path or branch-derived strings

```yaml
paths: [src/tmux.rs]
serves: [OBJ-005]
enforced_by: [tests/new_tmux_flow.rs, src/tmux.rs]
```

The worktree path MUST reach tmux as an argv element (`-c`), and a pane's `sh -c` script MUST NOT contain any branch-derived string. Every value that is interpolated (the `claude` binary path, the `op` binary path, the token reference) MUST be POSIX-single-quoted.

**Why:** This is the load-bearing control against shell injection through a branch or worktree name. The worktree-name validator in `cli.rs` rejects hostile characters too, but only as defense-in-depth. See ADR-0002.

### INV-008: `new` writes only the worktree path to stdout

```yaml
paths: [src/worktree.rs, src/git.rs, src/personal_issues.rs, src/lib.rs]
serves: [OBJ-001]
enforced_by: [tests/new_creates_worktree.rs]
```

On success `work-shmirk new` MUST print the absolute worktree path to stdout and nothing else. Status messages, and the output of every subprocess it runs, including `git` and `personal-issues`, MUST go to stderr.

**Why:** The shell wrapper captures stdout and `cd`s into it, so any other output breaks it. A `git` message once leaked into stdout and broke that. `personal-issues` runs with the new worktree as its cwd and its stdout is routed to stderr for this reason. See ADR-0003.

### INV-009: Only the publish job can write, and pull-request code never gets a write token

```yaml
paths: [.github/workflows/release.yml]
serves: [OBJ-007]
enforced_by: []
```

The release workflow MUST set `permissions: contents: read` at the workflow level and grant `contents: write` only to the `publish` job, which MUST run only for a `push` to `refs/heads/main` whose plan says a release is needed. It MUST trigger on `pull_request`, never `pull_request_target`, MUST NOT use `actions/cache` or any other cache, MUST NOT reference a secret other than `GITHUB_TOKEN`, and every `actions/checkout` MUST set `persist-credentials: false`.

**Why:** Pull-request code, a fork's included, runs in this workflow. `pull_request` gives it a read-only token, with no cache a pull-request run can't poison what a release build restores, and with no persisted credentials a later step can't reuse the checkout token through git. That leaves the write token reachable only from a merge to `main`. Nothing automated checks this, because a pull request runs the workflow it changes; review is the only enforcement.

### INV-010: The workflow runs only pinned code and never interpolates expressions into scripts

```yaml
paths: [.github/workflows/release.yml]
serves: [OBJ-007]
enforced_by: []
```

Every action the workflow uses MUST be referenced by its full 40-hex commit SHA, with the release version in a trailing comment. No `${{ }}` expression MUST appear in a `run:` script: values such as the version, tag, and commit MUST reach scripts as environment variables and be quoted in the shell. The version MUST match `^[0-9]+\.[0-9]+\.[0-9]+(-[0-9A-Za-z.-]+)?$` before it is used in a ref or file name.

**Why:** A tag can be moved, so an action pinned by tag can change under the release job, and a commit SHA can't. An expression interpolated into a script is parsed as shell, so a value containing shell metacharacters becomes code. Only `actions/checkout`, `actions/upload-artifact`, and `actions/download-artifact` are used; everything else is inline `bash` with `gh` and the REST API, so there is nothing else to pin.

### INV-011: What ships is what was checked

```yaml
paths: [.github/workflows/release.yml]
serves: [OBJ-007]
enforced_by: []
```

A release MUST be built from a commit that passed `cargo fmt --check`, clippy with `-D warnings`, and the tests on the `macos-26` runner, never `macos-latest`. `build` and `publish` MUST depend on that check, and each `check` and `build` job MUST check out the planned commit and fail unless `git rev-parse HEAD` equals it. When the tag already exists, the run MUST build the tagged commit only if it is an ancestor of, or identical to, the pushed commit, and only if its `Cargo.toml` version equals the tag's. `build` MUST assert that the binary is arm64, declares the minimum macOS version in `MACOS_MINIMUM`, and runs `--version`, and that the archive holds exactly `work-shmirk`.

**Why:** A tag pushed by hand onto an unreviewed commit is never built or published, and old code can't ship under a newer version. `macos-latest` is a label GitHub moves, so a gate on it would test a different system from the one the minimum names. The assertions check the finished binary rather than trusting the build flags. The same checks run on pull requests as a dry run, with `--locked` and a pinned toolchain (README "Development").

### INV-012: CI writes only tags and Releases

```yaml
paths: [.github/workflows/release.yml]
serves: [OBJ-006, OBJ-007]
enforced_by: []
```

The release workflow MUST NOT commit, run `git push`, or edit `Cargo.toml`. It MUST create a tag only when none exists, MUST NOT update or delete a ref, and MUST fail without touching a tag that exists but doesn't peel to the commit being built.

**Why:** A pipeline that can rewrite history or move a tag can make a released version mean different code. A release stays the result of one thing, merging the version bump (OBJ-006). When two runs create the tag at once, the loser gets HTTP 422 and handles it by re-reading the tag and comparing.

### INV-013: A published Release always carries both assets

```yaml
paths: [.github/workflows/release.yml]
serves: [OBJ-007]
enforced_by: []
```

`publish` MUST create the Release as a draft, upload the archive, then the checksums file, and publish the draft last. Before an upload it MUST delete a same-named asset whose state isn't `uploaded`, MUST NOT replace an uploaded archive, and MUST compute the checksums over the archive as downloaded back from the Release. A Release counts as complete only when it is published and carries both assets as `uploaded`.

**Why:** Users never see a half-populated Release, and a run cut short at any point is finished by the next run that carries the version. Checksums over the downloaded bytes describe what users actually get. See ADR-0005.
