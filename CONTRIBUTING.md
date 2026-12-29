# Contributing

Crochet is a Claude Code plugin: skills, written in markdown.
There is no build and no compiled output, so the files in the tree are the files
that ship.

## Short Links to Important Resources

- [Architecture](docs/ARCHITECTURE.md) — what the accepted decisions decided, in the present tense
- [Contributing guides](docs/contributing) — coding conventions and development workflow
- [Decisions](docs/decisions) — the numbered decision archive, and why things are as they are
- [Assessments](docs/assessments) — what each decision was assessed against, and by whom
- [Postmortems](docs/postmortems) — milestone retrospectives
- [Requests](docs/requests) — design documents written from here for another repository
- [Plans](docs/plans) — pre-series design and implementation documents, frozen and cited by path

The first link points at a file; the rest point at directories, and each of
those directories holds one. Git does not track empty directories, so a link
into an empty directory survives locally and dies on the first clone.

## Checks

```bash
sh t/git-zhi-subcommands.sh   # every git zhi subcommand the skills name exists
sh t/execute-selection-walkthrough.sh  # execute's selection protocol, driven in a scratch chain
sh xt/run.sh                  # the repo does what this document claims of it
git zhi docs check            # reachability, dead links, decision numbering, covers
git zhi docs health           # drift between a document's covers: paths and churn
```

What each check enforces is written in the check, not restated here.
`docs/contributing/development-workflow.md` describes how to validate a change,
and `docs/contributing/coding-conventions.md` describes what the skills must
hold to.

## Working here

Feature branches come off `pu` and return by pull request. `pu` is protected.

**Skills are written in Simplified Technical English** (ASD-STE100). This
applies to every file under `skills/`: each `SKILL.md` and its supporting
prompts and procedures. The rules, and what they do not cover, are in
`docs/contributing/coding-conventions.md`.

Update a live document before the change it describes, in one pull request. The
reasoning is in
[decision 0001](docs/decisions/0001-documentation-architecture.md).
