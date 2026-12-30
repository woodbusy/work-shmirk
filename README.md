# work-shmirk

A single Rust binary that wraps `git worktree` with optional Claude and tmux
integration.

## Install

### Prebuilt binaries

work-shmirk supports macOS 26 and macOS 27 on Apple Silicon. No other
platform is supported.

Each [GitHub Release](https://github.com/woodbusy/work-shmirk/releases)
carries two release assets, besides GitHub's source code archives. `<tag>`
is `v` followed by the version, for example `v0.1.0`:

- `work-shmirk-<tag>-aarch64-apple-darwin.tar.gz`: the binary for macOS on
  Apple Silicon
- `work-shmirk-<tag>-sha256sums.txt`: the SHA-256 checksum of that archive

The archive contains only the `work-shmirk` binary. The binary is not
signed; the checksums file is the integrity check.

In an empty directory, set the release, then download the archive and the
checksums file with either `gh` or `curl`:

```sh
tag=v0.1.0

# with gh
gh release download "$tag" --repo woodbusy/work-shmirk \
  --pattern "work-shmirk-$tag-aarch64-apple-darwin.tar.gz" \
  --pattern "work-shmirk-$tag-sha256sums.txt"

# or with curl
base="https://github.com/woodbusy/work-shmirk/releases/download/$tag"
curl -fLO "$base/work-shmirk-$tag-aarch64-apple-darwin.tar.gz"
curl -fLO "$base/work-shmirk-$tag-sha256sums.txt"
```

Verify the archive against the checksums file. The command prints
`work-shmirk-<tag>-aarch64-apple-darwin.tar.gz: OK` and exits non-zero on a
mismatch:

```sh
shasum -a 256 -c --ignore-missing "work-shmirk-$tag-sha256sums.txt"
```

Extract it and install the binary:

```sh
tar -xzf "work-shmirk-$tag-aarch64-apple-darwin.tar.gz"
mkdir -p ~/.local/bin
install -m 755 work-shmirk ~/.local/bin/
```

An archive downloaded with a browser is quarantined, and the quarantine
carries over through `tar` and `install`. Gatekeeper then blocks the
unsigned binary. Clear it with
`xattr -d com.apple.quarantine ~/.local/bin/work-shmirk`. Downloads with `gh`
or `curl` are not quarantined.

Check the installed binary runs:

```sh
~/.local/bin/work-shmirk --version
```

If `~/.local/bin` is not already on your `$PATH`, add it for zsh, the macOS
default shell, then open a new shell:

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
```

### From source

```sh
cargo install --path .
```

This installs a `work-shmirk` binary on your `$PATH`.

## Usage

```sh
work-shmirk new [--existing|-e] <worktree-name>
work-shmirk remove [<worktree-name>]
work-shmirk relink
```

- `work-shmirk new feature-x` creates a new branch `feature-x`, adds a worktree
  for it alongside the main checkout, optionally runs `copy_files` / creates
  symlinks, copies `.claude/dev-workflow.local.yaml` from the current worktree
  if present, optionally sets up `personal-issues`, launches a tmux 3-pane
  layout (with `claude` in the bottom-left pane) when `$TMUX` is set, and
  prints the new worktree path to stdout before exiting.
- `work-shmirk new -e existing-branch` checks out an existing branch instead
  of creating one.
- `work-shmirk remove feature-x` removes the symlinks, the worktree, and the
  local branch. Run with no argument from inside a worktree to remove that
  worktree. Refuses to default-target the main worktree.
- `work-shmirk relink`, run from inside a worktree, re-creates that worktree's
  symlinks under `<symlink_dir>/<worktree-name>/` from the current
  `symlink_dir` and `symlink_links`. Use it after changing the symlink config,
  when links were deleted or went stale, or for a worktree that predates the
  config. It takes no worktree-name argument and refuses to run in the main
  worktree. A symlink already at a destination is replaced, so running it
  again is safe. With `symlink_dir` unset it changes nothing.
  - It aborts before writing anything if an entry contains a `..` component
    (unlike `new`), if `symlink_dir` does not exist, or if the link directory
    is a symlink or overlaps the worktree.
  - It skips an entry, with a message, whose destination exists and is not a
    symlink, or whose parent directory under the link directory is not a real
    directory (for example, a symlink). The remaining entries are still
    linked, then it exits non-zero naming the skipped entries.
  - It creates the per-worktree link directory if missing, and any missing
    directories beneath it as real directories, but never `symlink_dir`
    itself: create `symlink_dir` first if you add it after the worktree
    exists.
  - A missing source is linked anyway, dangling, with a warning.

### Worktree-name validation

Worktree names must be a single path component (no `/`) and must not be the
path-traversal components `.` or `..`. They must not contain shell
metacharacters (`'`, `` ` ``, `$`, `\`, newline) or control characters. The
CLI rejects invalid names up front, before any subprocess runs.

## Configuration

Config lives in `<repo>/.work-shmirk/settings.json`. It is personal
configuration and must not be tracked by git: work-shmirk refuses to run when
the file (or the file a symlink points to inside the repo) is tracked, so a
repository cannot configure work-shmirk on your machine. Add `.work-shmirk/`
to your global gitignore.

The file may be a symlink to a file outside the repository, such as one in a
dotfiles repo.

Earlier versions also read `settings.local.json`. That file is no longer
supported, and work-shmirk errors when it finds one; move its contents into
`settings.json`.

### Schema

```jsonc
{
  // Issue tracker settings. Used to format the issue id passed to
  // `personal-issues set-current` (see `personal_issues`) and for tmux window
  // naming (see `tmux.project_name_substitution`).
  "issues": {
    "type": "linear",         // "github" | "linear" | "jira" | other
    // For "linear" and "jira" types, `project` controls case normalization:
    // when the branch prefix matches this value case-insensitively, the
    // configured spelling is used in the issue id (e.g. branch `eng-42-foo` +
    // `"project": "ENG"` → `ENG-42`). When no `project` is configured, or the
    // branch prefix does not match, the branch prefix is used verbatim; when
    // the branch has no prefix at all, `project` is used as the fallback
    // prefix. "github" uses the bare issue number (`42`); other types use the
    // branch prefix verbatim.
    "project": "APPFOO"
  },

  // Files to copy from .work-shmirk/<src> into <worktree>/<dest>.
  // Destinations are validated to remain inside the worktree.
  "copy_files": {
    "CLAUDE.md": "CLAUDE.md",
    ".env.template": ".env"
  },

  // Per-worktree symlink directory. Leading "~", "$HOME", and "${HOME}" are
  // expanded to the user's home directory. "~user" is not supported.
  // Empty string or omitted = feature disabled.
  "symlink_dir": "~/worktree-links",

  // Files inside the worktree to expose as symlinks under
  // <symlink_dir>/<worktree-name>/, created by `new` and re-created by
  // `relink`. All leading dots are stripped from the
  // link name: ".env" → "env", "..env" → "env". Entries that are empty or
  // that strip to empty ("..", "...", etc.) are rejected with an error.
  // A nested entry keeps its path below the link directory: ".claude/skills"
  // → <symlink_dir>/<worktree-name>/claude/skills. `new` and `relink` create
  // the missing directories, and `remove` removes them once they are empty.
  "symlink_links": [".claude/skills"],

  // Tmux integration.
  "tmux": {
    // If both this and issues.project are set, the first occurrence of
    // issues.project in the window name is replaced with this string.
    "project_name_substitution": "AF"
  },

  // personal-issues integration. Default false. When true, `new` runs
  // `personal-issues set-current <issue-id>` in the new worktree, where
  // <issue-id> is parsed from the branch name and formatted per `issues`
  // above. Skipped with a warning when the branch name has no issue
  // reference. A non-zero exit fails `new`. (`.claude/dev-workflow.local.yaml`
  // is always copied into the new worktree beforehand, regardless of this
  // setting.)
  "personal_issues": false,

  // Claude launch settings.
  "claude": {
    // 1Password secret reference (must start with `op://`) holding a
    // service account token. When set, the bottom-left pane runs
    // `op read <ref>`, exports the result as OP_SERVICE_ACCOUNT_TOKEN for
    // claude only, and starts claude. If the read fails or is empty, claude
    // is not started and you land in your shell. Requires the `op` CLI
    // signed in to your own 1Password account.
    "op_token_ref": "op://Private/claude-service-account/credential"
  }
}
```

## Security notes

work-shmirk only loads an untracked `settings.json`, so a repository cannot
ship settings that drive it. This does not cover a file you create yourself
from untrusted content.

On `work-shmirk remove`, config is read from the target worktree first, so a
hostile worktree could supply `symlink_dir` and `symlink_links` values. The
binary validates containment before deleting, but you should still only
`remove` worktrees whose contents you trust. `work-shmirk relink` reads config
the same way, from the current worktree first; it writes only inside the
per-worktree link directory and never deletes anything that is not a symlink,
but the same advice applies. See
[docs/10-foundations.md](docs/10-foundations.md) (ASM-006, ASM-007) for the
trust model and [docs/20-principles.md](docs/20-principles.md) for the
security rules maintainers must preserve.

### 1Password service account token

With `claude.op_token_ref` set, anything claude runs (including Bash tool
calls) inherits `OP_SERVICE_ACCOUNT_TOKEN`, so scope the service account to
only the vault Claude needs. The variable is unset again when claude exits, so
the shell you land in afterwards does not keep it.

## Binary override env vars

For testability the binary honors these env vars in all builds:

- `WORK_SHMIRK_CLAUDE_BIN` — path to the `claude` binary (default: `claude`)
- `WORK_SHMIRK_TMUX_BIN` — path to the `tmux` binary (default: `tmux`)
- `WORK_SHMIRK_GIT_BIN` — path to the `git` binary (default: `git`)
- `WORK_SHMIRK_PERSONAL_ISSUES_BIN` — path to the `personal-issues` binary
  (default: `personal-issues`)
- `WORK_SHMIRK_OP_BIN` — path to the 1Password `op` binary (default: `op`)

These can redirect work-shmirk's subprocess calls, so only trust the
environment you trust; see ASM-006 in
[docs/10-foundations.md](docs/10-foundations.md).

## Shell wrapper

`work-shmirk new` prints the worktree path to stdout on success. A shell
function can capture it to land in the new worktree automatically:

```sh
ws() {
  local target
  target=$(work-shmirk new "$@") && cd "$target"
}
```

Add this to your shell's rc file. The shell wrapper `cd`s into the new
worktree after `work-shmirk new` exits. When inside tmux a 3-pane layout is
also set up.

## Development

```sh
cargo build
cargo test --locked
cargo clippy --all-targets --locked -- -D warnings
cargo fmt --check
```

CI gates on the last three, as written, with Rust 1.95.0 on a GitHub-hosted
`macos-26` runner.
The toolchain is pinned so that new clippy lints do not fail the build
unannounced. To move to a newer toolchain, change `RUST_TOOLCHAIN` in
[`.github/workflows/release.yml`](.github/workflows/release.yml), which is the
one place it is set, and update the version named here. Nothing pins the
toolchain locally, so to reproduce the gate exactly, run the commands with
`cargo +1.95.0`.

## Releasing

To cut a release, bump `version` in `Cargo.toml` in a pull request and merge
it. The merge is the approval; there is no other step.

On every push to `main`, the [release workflow](.github/workflows/release.yml)
reads that version. When tag `v<version>` does not exist yet, it runs the
checks above on macOS 26 and builds the Apple Silicon binary with a macOS 26.0
minimum. Then it tags
the merged commit `v<version>` and publishes a GitHub Release with the assets
listed under [Prebuilt binaries](#prebuilt-binaries) and generated release
notes. Nothing is published unless every check passes. CI never edits
`Cargo.toml` or commits to any branch.

- **Preview.** Every pull request runs the same checks and builds against
  its own code, without publishing. The `plan` job's summary shows whether
  merging it would release, and which tag.
- **Already released.** A push whose version already has a complete
  published Release does nothing and succeeds, so ordinary merges that do not
  bump the version, and re-runs of finished runs, are safe.
- **Superseded.** Runs on `main` go one at a time, and a queued run is
  cancelled when a newer one queues behind it. If another commit lands on
  `main` before that run's `plan` job starts, that run does nothing.
  The run for the newer commit releases the version from that commit, if it
  still carries the version; a version bumped again in the meantime is never
  released.
- **Interrupted.** If a run fails or stops after creating the tag, the next
  run carrying that version, whether a re-run or a later push to `main`,
  completes the Release from the tagged commit. The tag is never moved.
  Until it completes, the Release stays a draft that users do not see.
- **Permissions error.** If publishing fails with a permissions error, look
  first at the repository's Settings > Actions > General > Workflow
  permissions, and at any organization policy that limits what the
  `GITHUB_TOKEN` may be granted. The `publish` job needs `contents: write`.

The workflow's security rules are load-bearing; see
[INV-009 to INV-013 in docs/20-principles.md](docs/20-principles.md) and
[ADR-0005](docs/decisions/ADR-0005-release-from-main-one-idempotent-workflow.md)
before changing it.
