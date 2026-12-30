---
name: review-steering-docs
description: Reviews the steering docs in docs/ for records that contradict each other, which the repo-docs check can't catch, and reports findings without editing. Use before merging a change to the records, after a batch of record edits, or when asked to review, audit, or sanity-check the steering docs, the threat model, or the architecture records.
---

# Review the steering docs

`scripts/repo-docs` proves that records are well formed and that their links resolve and cover each other. It can't tell whether the records agree. A record can say one component creates a key while another record places the key elsewhere and nothing carries it between them, and the check still passes. This review looks for that kind of disagreement.

Report findings. Don't edit records, because each finding usually has more than one valid fix, and choosing between them is the user's decision.

## Steps

1. Run `scripts/repo-docs`. If it fails, report its errors and stop: fix structure before reviewing meaning.
2. Run `scripts/repo-docs --review` to get the questions. They come from the `review` section of `docs/schema.yaml` and cover only the record types this project uses.
3. Read every file in `docs/` except `authoring.md`, plus the active ADRs in `docs/decisions/`. A contradiction usually spans files, so read them all unless they're too large to hold at once.
4. If the user names a change, such as a branch, a diff, or a list of IDs, ask every question about the records it touches, and use `scripts/repo-docs --show <ID>` to bring in each one's neighbors. Otherwise, ask every question about every record.

## Report

List the findings, most consequential first. For each one, give:

- the record IDs involved, with `file:line` from `scripts/repo-docs --index`
- the disagreement, in one or two sentences, quoting the conflicting words
- the possible fixes, and which records each would change
- whether a fix would settle an architecture decision, which needs an ADR under `docs/decisions/README.md`

Say which questions found nothing. If the review found nothing at all, say so in one line. A finding that needs more than a few record edits to resolve is a candidate for a ticket; offer to draft one.

If a question turns out to be ambiguous, or a finding fits none of them, say so, and suggest a change to the `review` section of `docs/schema.yaml`.
