# Authoring the steering docs

How to add and change records in the steering docs. Read the section for a record type before writing one. Each type's field list is generated from [schema.yaml](schema.yaml), which is the only place a field's meaning is written down; the bullets around it are the judgment calls. Architecture decisions have their own guide, [decisions/README.md](decisions/README.md).

## Rules for every change

- Get a new record's ID with `scripts/repo-docs --next <PREFIX>`. An ID is permanent once it merges to main, because other records and tickets cite it: never renumber or reuse it after that. Before then, renumber freely. If another branch merges the same ID first, the check reports a duplicate, and you renumber yours.
- Before you change a record, run `scripts/repo-docs --show <ID>` to see what cites it and the decisions behind it.
- Refer to other records by ID. Don't restate their content.
- Never delete a record that has reached main. To remove one, mark its heading `(retired)`, or `(superseded)` if another record replaces it, and cut it to a stub. If the removal is an architecture decision, write an ADR that lists the record in `retires` or `supersedes`. Otherwise, say why on the stub, under **Retired because** or in `superseded_by`.
- Write an ADR only for an architecture decision. [decisions/README.md](decisions/README.md) says what counts.
- Close a coverage gap rather than waiving it. A waiver in `schema.yaml` needs a reason, and the check fails once the gap it covers is closed.
- Run `scripts/repo-docs` after editing. If it says a generated section is stale, run it again with `--write`.
- Before merging a change to the records, run the `review-steering-docs` skill. The check confirms that records are well formed and linked; the review looks for records that contradict each other.
- If a section of a doc has no records, it contains the single line "None."

## Record format

A record is a heading, an optional yaml block, and a Markdown body that runs to the next heading:

````markdown
### <PREFIX>-<NNN>: <Title> (planned)

```yaml
<field>: <value>
<list field>: [<ID>, <ID>]
```

<The main prose, unlabeled.>

**Why:** <Another prose field, after its label.>
````

- The heading holds the ID, the title, and the status. Add `(planned)`, `(retired)`, or `(superseded)` after the title; an active record has no suffix.
- The yaml block holds structured fields only: references to other records, values from a fixed list, and lists of short strings. Leave it out when a record has none.
- The body holds the prose fields. The first is unlabeled. Each of the others is a paragraph that starts with its label in bold, in the order its type's field list gives. A labeled field may run to several paragraphs or a list. A body has no headings.
- Don't hard-wrap prose. Put file paths, commands, and settings in code spans.

A **stub** is what remains of a retired or superseded record: its heading, plus `superseded_by` or **Retired because** when no ADR covers it. Git history keeps the rest.

Planned and active records are live. Live text must not cite a stub, except in an ADR or another stub.

## Foundations

### Objectives

An objective is an outcome the project must deliver.

- Write what must be true, not how.
- Keep an objective only if failing it would make the project not worth using.

<!-- generated: fields OBJ -->

Fields of OBJ records, from `docs/schema.yaml`. The yaml block fields come first, then the prose.

- Unlabeled prose, the statement: What must be true, as a property of the system that someone could check.
- **Why:**

<!-- end generated -->

### Assumptions

An assumption is something the design relies on but the project doesn't control. That includes fixed conditions the design works within, such as the platform.

- Use `fixed` only for a condition the project couldn't choose otherwise. If it could, record it as an invariant, or as an ADR if it's an architecture decision.
- When an assumption turns out to be false, retire it and change the records that rest on it. Write an ADR when the response changes the architecture.

<!-- generated: fields ASM -->

Fields of ASM records, from `docs/schema.yaml`. The yaml block fields come first, then the prose.

- `verification`: one of assumed, unverified, verified, fixed. assumed: taken on trust, not something this project can test. unverified: a factual claim to check before building on it. verified: checked, with how it was checked said in the statement. fixed: a condition the design must work within and the project can't change, such as the platform, which isn't in doubt.
- Unlabeled prose, the statement
- **If false:** The records that break and what has to change if the assumption fails, so the cost of being wrong is visible before anyone builds on it.

<!-- end generated -->

## Invariants

### Invariants

An invariant is a rule you would block a merge for. It says what must hold, not how.

- Most repositories have zero to a few. Don't invent them to fill the file.
- Add `paths` once the code it constrains exists, so `--applies-to <file>` finds the invariant.

<!-- generated: fields INV -->

Fields of INV records, from `docs/schema.yaml`. The yaml block fields come first, then the prose.

- `paths` (optional): list of strings. Path globs of the files the invariant constrains, once code exists. `--applies-to <file>` lists the invariants whose globs match.
- `serves` (optional): list of OBJ IDs. Objectives this invariant exists to deliver.
- `enforced_by`: list of strings. Checks that block a merge when the invariant breaks, such as a test, a lint rule, or a CI job. Empty until one exists.
- Unlabeled prose, the statement: A testable rule, written as MUST or MUST NOT, that says what must hold and not how.
- **Why:**

<!-- end generated -->
