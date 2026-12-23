---
stability: 2
covers:
  - skills
  - .claude-plugin/plugin.json
  - t
  - xt
---

<!-- ABOUTME: What the accepted decisions jointly decided about crochet, in the present tense. -->
<!-- ABOUTME: Each claim cites the decision it came from; the argument stays in the archive. -->

# Crochet Architecture

Crochet is a Claude Code plugin — an intelligence layer for
[git-zhi](https://github.com/perigrin/git-zhi). It provides skills that drive an
SDLC pipeline over a chain of issues.

This document is a synthesis of what the accepted decisions decided
[[0004](decisions/0004-architecture-synthesis.md)]. Each claim cites its source.
A reader who wants the current state reads only this; a reader who wants the
argument opens the decision. The citations are the bibliography — there is no
separate list, because a list is somewhere a decision can sit while being cited
nowhere.

## Project Structure

```
.claude-plugin/plugin.json   — plugin manifest (name, version, skills directory)
skills/<name>/SKILL.md       — skill definitions (the LLM instructions)
skills/<name>/*.md           — supporting files (agent prompts, templates, procedures)
docs/                        — the live layer and the archive
t/, xt/                      — product and project checks
```

**Three documents, three referents**
[[0001](decisions/0001-documentation-architecture.md)]. What this is (the
codebase, present tense, live) is this document. How to work on it (the DevEx
tooling, present tense, live) is `CONTRIBUTING.md` and `docs/contributing/`. Why
it is like this (both, historically, archive) is `docs/decisions/` and
`docs/postmortems/`.

**The live layer must be true now and is rewritten in place; the archive is
append-only and true as of its date**
[[0001](decisions/0001-documentation-architecture.md)]. Every line in the live
layer is a line someone must keep true forever, so the layer is deliberately
stingy and needs eviction as much as addition. `CLAUDE.md` is not a fourth
document: it is the agent's door onto the live layer and imports it rather than
restating it, because for an agent an import is static linking and a pointer is
a lookup that may not happen.

**The decision series is one genus, one number space, one directory**
[[0001](decisions/0001-documentation-architecture.md)]. Files are
`NNNN-kebab-title.md`; the number is the citation and the title is free to
change. `state:` carries only what a human declares — `proposed`, `accepted`,
`declined`, `superseded`. Whether a decision was *built* is not among them: it
is derived from commit trailers, because a declared state is an act of judgment
and a derived one is a fact about the world.

**Mutability follows state, and the links between decisions are bidirectional**
[[0001](decisions/0001-documentation-architecture.md)]. A `proposed` entry may
change freely; at `accepted` it freezes — immutable in content, append-only in
status — and the only way to change what it says is to supersede it.
`supersedes`/`superseded-by` and `amends`/`amended-by`
[[0003](decisions/0003-acceptance-by-refinement.md)] are each written both ways,
in one commit. That duplicates a fact deliberately: an archive document is read
alone constantly, so the relation has to be legible from either end. The
consistency obligation is discharged mechanically by `xt/run.sh` rather than by
discipline, because orphan links and cycles are cheap to check and remembering
is not.

**Compiler, not runtime**
[[0001](decisions/0001-documentation-architecture.md)]. Guardrails live in the
repository being checked, not in this plugin. In-repo checks and in-repo
documents version together, so no commit exists where they disagree about what
is enforced; and the mechanism is ecosystem-shaped, which a plugin cannot know
until it arrives. Crochet ships the pattern and the repository ships the
instance. The testable form: a repository crochet onboarded should still pass
its own checks with crochet uninstalled.

There is no build and no compiled output. The files in the tree are the files
that ship, so the thing that is read and the thing that runs are one file.

## High-Level System Diagram

```
superpowers:brainstorming → crochet:assess → crochet:refinement →
crochet:chain-review → crochet:execute → crochet:review → crochet:postmortem
```

**The pipeline is a loop that can be entered at any point**
[[0003](decisions/0003-acceptance-by-refinement.md)]. A gate is mandatory not
because it must run in its nominal position but because its artifact may not be
permanently absent. So a gate never refuses to start: it backfills what is
missing, at cursory quality, and continues. Work arriving half-built is a legal
entry point; finishing without the artifacts is not.

**Three gates are mandatory — assess, review and postmortem**
[[0003](decisions/0003-acceptance-by-refinement.md)]. Those produce judgments
and nothing else produces them. Brainstorming, refinement and execute are
methods: each produces an artifact, so each is optional whenever that artifact
arrives another way. Chain-review is mandatory only when a chain exists.

**Assessment produces the acceptance**
[[0003](decisions/0003-acceptance-by-refinement.md)]. A decision is accepted when
assessment reaches a fixed point among participants of whom at least one is
neither the author nor a role that holds no view. Refinement records the outcome;
it does not decide it.

A legal skip is one whose property was established another way and recorded. An
unrecorded skip is an omission however reasonable the judgment behind it,
because nothing distinguishes it from having forgotten.

## Core Components

A **skill** is a `SKILL.md` file with `name` and `description` frontmatter
followed by instructions an agent follows. Claude Code loads a plugin's skills
only from `skills/<name>/SKILL.md`, and a user invokes one as `/crochet:<name>`,
with any trailing text reaching the skill as its arguments. An internal skill
carries `user-invocable: false` in its frontmatter, which keeps it off the `/`
menu while other skills still invoke it by name, and says so in its own text.

| Skill | Role |
|---|---|
| `assess` | Analyses a spec against the codebase and chain; produces a gap analysis |
| `refinement` | Decomposes a spec into a git-zhi chain of issues |
| `chain-review` | Gate between refinement and execute; runs the two lenses below |
| `execute` | Drives the execution loop, issue by issue |
| `review` | Gate between execute and postmortem; reviews the delivery's diff against the decision, and the live documents against the diff |
| `postmortem` | Milestone retrospective, written to `docs/postmortems/` |
| `install` | Installs the git-zhi binary and its companion commands |
| `preflight` | Runs first in every skill; checks git-zhi, returns the capabilities map, reports pipeline position |
| `verify` | On-demand environment health check, deeper than preflight |
| `onboard` | Walks a repository through git-zhi adoption |
| `import` | Brings tickets in from an external tracker |
| `report` | Renders narrative reports from templates |
| `alignment` | Coverage lens: does the chain cover its spec? Called by `chain-review`, which hands spec and chain to `paad:alignment` where it is installed |
| `pushback` | Plan-quality lens: sizing, dependencies, criterion executability. Called by `chain-review` |
| `discernment` | Convergence mechanism: rounds of independent participants to a fixed point. Called by `assess`, `chain-review` and `review` |
| `how-to-use-git-zhi` | Agent-facing command reference, consulted before running `git zhi` |

`preflight`, `alignment`, `pushback`, `discernment` and `how-to-use-git-zhi`
are internal: `user-invocable: false`.

**The chain reaches a document-reading skill as a document.** `git zhi
milestone show <m> --format markdown` renders a milestone and its issues as one
file, so a skill that compares documents, such as `paad:alignment`, reads the
chain the way it reads a plan. The rendering is a copy: editing it changes
nothing, so a change a reader proposes is made through the CLI. Where
`paad:alignment` is available, chain-review runs it over the spec and the
rendered chain, and crochet's own alignment lens keeps only what a document
cannot show: dependency direction against the codebase, and whether each issue
carries negative scenarios. `paad:alignment` waits on the user between findings,
so it runs in chain-review's own session rather than as a dispatched lens.

**Refinement dispatches four roles in sequence**, each with its own system
prompt in `skills/refinement/`:

1. **Architect** (`architect-prompt.md`) — reads the spec and codebase, creates the milestone
2. **Decomposer** (`decomposer-prompt.md`) — breaks the spec into issues with dependencies and positive acceptance criteria
3. **SQE** (`sqe-prompt.md`) — adds negative scenarios, and never reads implementation code
4. **Technical writer** (`techwriter-prompt.md`) — adds documentation steps and standalone doc issues

The SQE's isolation from implementation code is structural: a role that has not
seen the code cannot write a test that merely restates it.

**Execute nests two loops.** The inner loop is an iterative TDD cycle per issue,
with a simplification pass as its gate. The outer loop reads sanbao metrics to
choose a review tier, then validates with PAAD skills, allowing up to three
reopen cycles per issue before the issue is reported as stuck.

**Execute reads `wip_limit` and dispatches no more workers than it permits**
[[0002](decisions/0002-worker-identity.md)]. `wip_limit` caps issues in progress
across the chain and git-zhi enforces per-worker WIP of one independently, so
the two compose into a parallelism throttle without anything being added. A
`wip_limit` of zero means no limit rather than no workers.

**Execute re-dispatches on every worker's return, and ends when no worker is
live and its pool is empty** [[issue-26-selection](assessments/issue-26-selection.md)],
not when the ready set is empty, because a live worker's close can unblock
more. A stand-down that leaves its issue pending or reopened pauses dispatch
until a live worker returns, and ends the run when none is live, so a
`wip_limit` slot held from outside the run cannot turn re-dispatch into a loop.

**Every subagent crochet dispatches names its model, and the role decides
which.** Dispatches made inside another plugin's skill, such as paad's
sub-lenses, are that plugin's to choose. Judgment runs on `opus`: a gate
reviewer, a review lens, a discernment participant (assessment's included), a
refinement role. A gate that wrongly passes a change costs more than the tokens
a stronger model spends. Mechanical work runs on
`haiku`: a runner executes the acceptance criteria and the test command, writes
their raw output to files and gives no verdict, and the reviewer after it reads
those files rather than the runner's summary, because a cheap model can misread
why a command failed. A dispatched worker runs on the model its issue's `model:`
label names: `sonnet` for contained, fully specified work, and `opus` otherwise
or when the label is absent. On the one-worker path nothing is dispatched, so
the worker runs on the session's model whatever the label says. A dispatch that
leaves the model unset inherits the parent session's, so the rule would hold
only by accident of which session ran it.

## Data Stores

**The chain is git-zhi's, and crochet reaches it only through the CLI**
[[0002](decisions/0002-worker-identity.md)]. Nothing here reads or writes
`refs/zhi/` directly, the same way porcelain does not touch plumbing. The chain
sits outside the document triad: it is transient work state, which is why
nothing durable cites it and durable citations point at commits instead
[[0001](decisions/0001-documentation-architecture.md)].

**Assignment is a hint, not a lock**
[[0002](decisions/0002-worker-identity.md)]. It expresses intent; ownership is
the actor on the in-progress transition. An assignment attracts its own worker
and repels nobody, so the orchestrator assigns only issues that are currently
unassigned and never dispatches for an issue assigned outside its own worker
set. That is how execute chooses: before every pick, with one worker or many,
the orchestrator assigns one unassigned issue from the milestone's ready set to
the worker's token, and the worker's bare `next` hands that issue over. `next`
is not scoped to a milestone, and workers that call it before any has started
receive the same issue, so a worker left to choose for itself drifts off the
milestone or duplicates another's pick. When a worker stands down, the
orchestrator gives its assignment back, but only while the assignment still
carries that worker's token, so one set by anyone since is never touched; a
start lost to another actor is left alone even while the token still matches,
because that issue is in progress under the other actor
[[issue-26-selection](assessments/issue-26-selection.md)]. A run that dies leaves
issues bearing a token no live worker matches, which is why execute clears, at
start-up, assignments carrying an `agent:` token without its own run's
`agent:<run-id>-` prefix — a run holds a token per pick rather than one.

The capabilities manifest at `.claude/crochet/capabilities.json` is
machine-specific and gitignored. It records what is installed on one machine, so
it is never a claim about the repository.

## External Integrations

**git-zhi** holds the chain and is the only interface to it. The version this
plugin depends on is declared as `git_zhi_min_version` in
`.claude-plugin/plugin.json`; `crochet:preflight` compares the installed binary
against it, and `xt/run.sh` checks the same claim. A dependency on another
repository belongs there rather than in an acceptance criterion, because a
criterion satisfiable only by another repository shipping something cannot go
green by any work done here.

**superpowers** and **paad** are optional. Each integration point reads the
capabilities map preflight returns and takes one form: if the skill is
available, delegate to it; otherwise, an inline fallback. Crochet never
reimplements what either already provides, and the map is re-derived on every
invocation rather than cached, so it cannot drift from what is installed.

A crochet skill is never guarded behind a capability check. Every one ships in
this plugin, so there is nothing to detect and the guarded branch would never
run.

## Security Considerations

**Identity is for coordination, never authorization**
[[0002](decisions/0002-worker-identity.md)]. A declared identity is unverified —
`ZHI_ACTOR=agent:someone-else` is accepted as given, and should be. The field
exists so workers can avoid each other's work, not so anything can be granted or
withheld on the strength of it.

**A transition's actor resolves from the environment**
[[0002](decisions/0002-worker-identity.md)]: an explicit `--actor` flag where one
exists, then `ZHI_ACTOR`, then the git author. No write command takes `--actor`,
so on the write path `ZHI_ACTOR` is the top of that order by commitment rather
than by oversight. Every agent in one repository inherits the same git author,
so without a declared identity they all resolve to the same actor and mutual
exclusion excludes nothing.

**Identity is set on each `git zhi` command**
[[0002](decisions/0002-worker-identity.md)]. It is declared once for the
process, so that the read side and the write side resolve the same actor and
nothing passes a different one by flag. Where each shell command is its own
process, as in agent harnesses where an `export` does not survive between
invocations, setting the same token on each command is that single declaration.

**The token is opaque and never derived from the milestone name**
[[0002](decisions/0002-worker-identity.md)] — milestones share prefixes, and a
derived token would let one run's reclamation clear another's assignments. 0002
mints it per run; execute mints a fresh one for every pick, so a token is used
for exactly one issue, because a reused one makes `next` return an earlier
reopened issue instead of the new pick
[[issue-26-selection](assessments/issue-26-selection.md)].

## Development and Testing

**Tests come in two kinds** [[0001](decisions/0001-documentation-architecture.md)],
the Perl convention rather than an invention. `t/` tests the product: does the
code do what this document claims. `xt/` tests the project: does the repository
do what `CONTRIBUTING.md` claims. Neither ships to a consumer.

`xt/run.sh` runs itself against `xt/fixture`, which is broken on purpose. A
runner that can no longer fail has failed open, and nobody would notice.

**The enforcement ladder** [[0001](decisions/0001-documentation-architecture.md)]
governs where a rule goes:

| Rung | Mechanism | Cost | Guarantee |
|---|---|---|---|
| 1 | make the wrong thing impossible | once | total |
| 2 | make it fail loudly: hook, linter, CI, test | once | deterministic |
| 3 | put it in the agent's prompt | every invocation | strong prior |
| 4 | state it for humans to remember | every reader | hope |

Each rung down costs more, forever, and guarantees less. If a rule has to be
strict, it cannot be prose. The placement rule follows: the right home for a
piece of documentation is inside the error message of the guardrail that
enforces it.

**Doc-first** [[0001](decisions/0001-documentation-architecture.md)]: update the
live document first, then build to match, in one pull request. This is TDD at
architecture altitude — the document is briefly false on the branch, and that is
the red state rather than a defect. The honest asymmetry is that a test is
machine-checkable and an architecture statement is not, so this buys the
discipline and not the proof. What it does buy is that a document asserting
something never implemented becomes unreachable rather than detectable.

**`Implements:` trailers are the citation form**
[[0001](decisions/0001-documentation-architecture.md)]. Every commit
implementing a numbered decision carries `Implements: NNNN` in its final trailer
block, where git parses it as a trailer rather than as prose. That is the whole
mechanism; the relation is recovered by searching, and whether a decision was
built is a query rather than a field.

**Review reads the live documents against the delivery's diff**
[[0008](decisions/0008-doc-first-enforcement.md)]. Doc-first is a rule about what
a change must contain, and nothing mechanical can judge whether a document still
says something true after a change — so the enforcement is a judgment at review,
backed by a mechanical check that catches only the coarsest failure: an accepted
decision with an implementing commit that no live document cites. That backstop
is deliberately weak, and a green one is not evidence that any document is
complete.

*How* to validate a change, branch, add a skill or cut a release lives in
`docs/contributing/development-workflow.md`. This document says what the parts
are; that one says how to work on them.
