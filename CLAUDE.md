# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Map for agents: start here, follow pointers. Each doc owns one thing.

## Documentation map

| Doc | Owns |
|-----|------|
| [README.md](README.md) | User-facing: install, usage, config schema, env vars, dev commands |
| [Steering docs](#steering-docs) | Purpose, non-goals, objectives, assumptions, invariants, and architecture decisions, including the security design, the trust model, and the release workflow's rules |

## Quick reference

```sh
cargo build
cargo test --locked                          # CI gate; toolchain in README "Development"
cargo test --test new_creates_worktree       # single integration test file
cargo test -- some_test_name                 # single unit test by name
cargo clippy --all-targets --locked -- -D warnings
cargo fmt --check
cargo install --path .                       # install the work-shmirk binary
```

## Architecture (one screen)

The crate splits a thin CLI dispatcher (`lib.rs::run` → `cli.rs`) from per-concern modules so each can be unit-tested in isolation:

- `worktree.rs` orchestrates the `new` flow; `removal.rs` orchestrates `remove`; `relink.rs` orchestrates `relink`. These are the only modules that compose the others, apart from `config.rs` calling `git.rs` for its tracked-file check.
- `git.rs` wraps the `git` CLI (each call takes a `cwd` so tests can drive it without a process-wide chdir).
- `config.rs` loads `.work-shmirk/settings.json`, refusing it when git tracks it (INV-001). Also home to path-containment validation and `select_config_dir`, the per-worktree-first config-dir selection shared by `remove` and `relink`.
- `tmux.rs`, `copyfiles.rs`, `symlinks.rs`, `personal_issues.rs` are the side-effect modules invoked from `worktree.rs` / `removal.rs` / `relink.rs`.
- `issue.rs` is pure: branch-name → issue ref → formatted tracker id.
- `cli.rs::parse_worktree_name` rejects names containing characters hostile on filesystems, in branch-name tool integrations, and in shells; it is defense-in-depth rather than a load-bearing control. Downstream code also POSIX-single-quote-escapes everything it interpolates.

The Rust process **never changes its own cwd**. Every module takes paths explicitly so tests can run in parallel against tempdir-backed repos.

## Workflow rules

- **Respect the invariants.** Before changing a file, run `scripts/repo-docs --applies-to <path>` and honor what it lists. Don't relax an invariant, or reverse an active ADR, without explicit user direction.
- **New subprocess calls go through `*_bin()`.** Route every `claude`/`tmux`/`git`/`personal-issues` invocation through the matching helper so tests can stub it via `WORK_SHMIRK_{CLAUDE,TMUX,GIT,PERSONAL_ISSUES}_BIN`.
- **Integration tests use `TestEnv`.** `tests/common/mod.rs::TestEnv` builds a tempdir-backed git repo, writes stub `claude`/`tmux`/`personal-issues` scripts, and points the binary at them via `WORK_SHMIRK_{CLAUDE,TMUX,PERSONAL_ISSUES}_BIN`. `TMUX` is unset by default; tests that exercise the tmux flow set it explicitly.
- **Ship docs with the code change.** When you change behavior covered by the steering docs, the README, or the architecture summary above, update the relevant doc in the same PR.

## Steering docs

The steering docs in `docs/` say what this project is for and the rules its code follows, as records with IDs of the form `<PREFIX>-<NNN>`. Read [docs/authoring.md](docs/authoring.md) before adding or editing a record, and run the `review-steering-docs` skill before merging a change to the records.

| Doc | Owns |
|-----|------|
| [docs/10-foundations.md](docs/10-foundations.md) | Purpose, Non-goals, Objectives (OBJ), Assumptions (ASM) |
| [docs/20-principles.md](docs/20-principles.md) | Invariants (INV) |
| [docs/decisions/](docs/decisions/README.md) | Architecture decision records (ADR), one per file, and when to write one |
| [docs/authoring.md](docs/authoring.md) | The record format, the rules for every change, and how to write each record type |
| [docs/schema.yaml](docs/schema.yaml) | Each record type's fields and their meaning, the coverage rules, and the review questions |

Commands, all run from the repository root by `scripts/repo-docs`, which pins the repo-docs release:

```bash
scripts/repo-docs                     # check the docs; runs in pre-commit and CI
scripts/repo-docs --write             # regenerate generated sections, then check
scripts/repo-docs --index [PREFIX]    # list records with status, title, and location
scripts/repo-docs --show ID           # a record, what it cites, and what cites it; run before changing one
scripts/repo-docs --applies-to PATH   # the live invariants that constrain a file; run before changing it
scripts/repo-docs --refs ID           # records and prose lines that mention an ID
scripts/repo-docs --next PREFIX       # the ID for a new record
scripts/repo-docs --reference         # the schema language
```
