# Decisions

Each file records one architecture decision (ADR): a settled choice about the structure of the system this project builds, the alternatives that were weighed, and why they lost. The other steering docs say what is true now, and git history says what changed and when. An ADR says why the system is built the way it is. Most decisions aren't architecture decisions, and most changes to the steering docs don't need an ADR.

The shape of an ADR is defined by the `ADR` type in [../schema.yaml](../schema.yaml), listed under [Fields](#fields), and checked by `scripts/repo-docs`.

## What counts as architecture

Architecture is the system's structure:

- which components exist, and where each one runs
- which trust boundaries separate them
- how data and authority flow between them
- which technology they're built on
- where state and configuration live, and who can change them

To test a choice, ask what would change if it had gone the other way. If a component, a boundary, or a flow between them would be added, removed, or moved, or the system would be built on different technology, the choice is architectural. If only a rule's wording, a policy's content, a setting, or a judgment about risk would change, it isn't.

When a decision isn't architectural, record the reason where the decision lives: one sentence naming the alternative that lost and why.

| Decision | Where it goes |
|----------|---------------|
| Whether a rule is a default or a hard rule | The record itself. When an invariant replaces a principle, set the principle's `superseded_by` |
| What a policy allows | The record that carries out the policy, with the reason under its **Why** |
| How a tool is configured | The record it follows from, or CLAUDE.md |
| What the project does and doesn't cover | The objectives, or a non-goal in `docs/10-foundations.md` |
| How the steering docs or the development workflow work | `docs/authoring.md`, `docs/schema.yaml`, or `CLAUDE.md`, with the reasons in the commit message |

## When to write one

Write an ADR for an architecture decision when all of these hold:

- The choice is settled. A choice still under investigation is a ticket. Write the ADR when the choice is made.
- You can name at least one real alternative that lost.
- Later work will build on it, so reversing it once that work exists would be expensive.
- No existing ADR already settles it.

Don't write an ADR to record a design as you sketch it. Write one when a structural choice is settled enough that the next piece of work depends on it.

## What goes elsewhere

| Change | Where it goes |
|--------|---------------|
| A record edit that carries out an existing ADR | The record, citing the ADR, and the commit message |
| A correction or clarification that leaves the design as it was | The record, and the commit message |
| A fact or rule with no real alternative | A record in the steering docs |
| A choice not yet made | A ticket |

Retiring or superseding a record needs an ADR only when the removal is itself an architecture decision. [../authoring.md](../authoring.md) says how to retire one either way.

## Keep it short

Most decisions need a sentence or two per section. Cite records by ID rather than restating them.

## Lifecycle

- Name the file `ADR-NNNN-short-slug.md`, with the number from `scripts/repo-docs --next ADR`. Like any ID, the number is permanent once it merges to main, and yours to change before then.
- Don't change the substance of an active ADR. Supersede it instead.
- An ADR that turns out not to record an architecture decision is retired with `retired_because`, not deleted. Move its reasoning to where the first table sends it, and replace citations of it in live records.

## Fields

<!-- generated: fields ADR -->

Fields of ADR records, from `docs/schema.yaml`. The frontmatter fields come first, then the prose.

- `status`: one of planned, active, retired, superseded. An ADR is active when it merges. To change a decision, write a new ADR that supersedes this one, and set this one to superseded in the same change.
- `provenance`: one of original, reconstructed. original: written when the decision was made. reconstructed: written up afterwards from existing docs or memory, so the alternatives and reasons may be incomplete.
- `date`: date (YYYY-MM-DD). When the decision was made, or when it was written up if reconstructed.
- `derives_from`: list of any IDs. Records the decision rests on.
- `supersedes` (optional): list of any IDs. Records, earlier decisions included, that this one replaces, which must have status superseded.
- `retires` (optional): list of any IDs. Records this decision removed, which must have status retired.
- Sections, in order: Context, Decision, Alternatives rejected, Tradeoffs and consequences.

<!-- end generated -->

## Template

```markdown
---
id: ADR-NNNN
title: <decision in a few words>
status: active
provenance: original
date: <YYYY-MM-DD>
derives_from: [<IDs the decision rests on>]
---

## Context
<The forces at play, citing IDs.>

## Decision
<What was decided.>

## Alternatives rejected
<Each alternative, with the reason it lost.>

## Tradeoffs and consequences
<What this costs, what it rules out, and what would make us revisit it.>
```

Add `supersedes: [ADR-NNNN]` or `retires: [<ID>]` to the frontmatter when they apply.
