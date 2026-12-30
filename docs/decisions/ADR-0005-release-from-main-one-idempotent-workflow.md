---
id: ADR-0005
title: Release from main on a version bump, in one idempotent workflow
status: active
provenance: reconstructed
date: 2026-12-29
derives_from: [OBJ-006, OBJ-007, INV-012, INV-013, ASM-008]
---

## Context

Releasing has to cost one merge (OBJ-006) while publishing only checked, complete releases (OBJ-007). The workflow runs on GitHub Actions, where a run can be cancelled, re-run, or overtaken by a newer push at any point.

## Decision

`.github/workflows/release.yml` runs on every push to `main` and on every pull request. A `plan` job reads the `Cargo.toml` version and asks the GitHub API whether tag `v<version>` and a complete published Release exist. When the Release is missing or incomplete, `check`, `build`, and `publish` run in that order, chained with `needs:` in this one workflow. `publish` creates the tag if absent, then a draft Release, then uploads the archive and the checksums file, then publishes the draft, so every step can be repeated and the next run finishes whatever an interrupted one left. Pushes share one concurrency group without cancelling a running release, and a run whose commit is no longer the head of `main` does nothing. A pull request runs the same plan, checks, and build against its own code and never publishes. Merging the version bump is the only approval.

## Alternatives rejected

- A separate build workflow triggered by the tag. A tag created with `GITHUB_TOKEN` triggers no workflow, so it would never run.
- Deciding whether the tag exists from the checkout. The checkout is shallow and has no tags, so the plan asks the remote, and any API error other than a 404 fails the run instead of being read as "absent".
- A manual trigger or an approval gate (`workflow_dispatch`, an `environment:`). The merge of the version bump is already the review, so a gate would add a step without adding a check.

## Tradeoffs and consequences

The workflow is mostly inline `bash` against the REST API, which is more code than a release action would be, and the idempotent ordering is the part most worth reading before changing it. It uses only three actions (INV-010). A run that loses the race to a newer push releases nothing and relies on the newer run to release the version it carries; a version bumped again in the meantime is never released. This rests on ASM-008.
