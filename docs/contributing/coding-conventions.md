---
stability: 2
covers:
  - skills
---

<!-- ABOUTME: Conventions for writing crochet's skill files. -->
<!-- ABOUTME: Covers skills/ — the markdown that is the product. -->

# Coding Conventions

Crochet's deliverables are markdown. A skill file is not documentation about a
program; for an agent it *is* the program, so these conventions govern the
product rather than its description.

## Skill files

Every skill lives at `skills/<name>/SKILL.md` and opens with YAML frontmatter
carrying `name` and `description`. That filename is what Claude Code loads; a
skill under any other name installs, lists nothing and runs nothing. Supporting
files — agent prompts, templates, procedures — sit beside it in the same
directory, and `SKILL.md` names each one it uses.

A skill users invoke takes its arguments directly: Claude Code appends them, or
fills `$ARGUMENTS` where the skill has one. An internal skill sets
`user-invocable: false` and says so in its own text, so the frontmatter and the
prose both carry the claim.

## ABOUTME comments

Files carry two `ABOUTME` lines, as an HTML comment placed immediately after the
YAML frontmatter:

```markdown
---
name: example
description: ...
---

<!-- ABOUTME: One line saying what this file does. -->
<!-- ABOUTME: A second line naming what it covers or depends on. -->
```

The HTML-comment form is what every ABOUTME-bearing file in this document's
scope already uses. It is recorded here because it was previously settled by
imitation, which meant every agent that met it decided again — and because the
count that stood here before ("ten of the twelve") was true of no scope in the
repository on the day it was written.

## Conventions the skills must hold to

- **All chain interaction goes through the `git zhi` CLI.** Never read or write
  `refs/zhi/` directly. The CLI is porcelain over plumbing, and the plumbing is
  not a supported interface.
- **State the git-zhi prerequisite inline.** Each skill checks `which git-zhi`,
  or delegates to `crochet:preflight`, in its own text. There is no include
  mechanism in this format, so there is no shared block to reference.
- **Skills are idempotent.** Re-invoking one on partial state resumes from
  wherever the chain actually is, rather than assuming a clean start.
- **Never reimplement an available skill.** Where superpowers or paad provides
  a capability, delegate to it behind the conditional pattern and keep the
  inline fallback simple.
- **Probe for a capability, do not test for a filename.** A stale symlink can
  exist on `$PATH` and no longer dispatch, so `git zhi <sub> --help` answers the
  real question where `test -x` does not.

## What a decision's acceptance criteria may say

A decision carries runnable acceptance criteria, in the form
`0001-documentation-architecture.md` requires: one runnable command per checkbox
line, in a paren-wrapped backtick span, so that `git zhi verify` can run it.
Refinement carries them onto the milestone it creates, which is why `git zhi
verify` reads a milestone body at all.

**Four constraints on what such a criterion may be**, each learned by shipping a
criterion that broke it. None is a rule about whether criteria belong in a
decision — 0001 settles that and says they do. A rule here that contradicted it
would be prose one import away overriding an accepted decision, which is rung 4
pre-empting rung 1 of 0001's own ladder.

**A decision naming a specific test is a decision that decays when the test is
renamed.** `0002-worker-identity.md` predated this rule and carried five
runnable criteria, one of them a probe script. When that script was deleted the
criterion became permanently unrunnable and nothing detected it: the citation
check here rejects a file-and-line reference, not a filename that stopped
existing. The section has since been removed from that decision — not as an
amendment, because a criterion that should never have been in a decision is a
defect in it rather than a position it took. All five of those criteria broke
this constraint or the one below it, which is what made the removal right.

**And no criterion should be satisfiable only by another repository shipping
something.** That probe's subject was git-zhi's behaviour rather than this
repository's. A criterion of that shape cannot go green by any work done here,
so it blocks a milestone on an external release and reports the wait as a
failure. The same defect appeared again in `rfc-0003`, where an issue's
criterion was `git zhi verify --help | grep -q 'pending'` and sat red until
git-zhi cut 0.7.1.

Where crochet genuinely depends on another repository, the dependency belongs in
`git_zhi_min_version`, which `crochet:preflight` reports on and `xt/run.sh`
compares against the installed binary. That is a claim this repository can check.

**And no criterion should be pinned to a path a later decision can legitimately
move.** `0001-documentation-architecture.md` carried the criterion
`an architecture doc exists under docs/`, checked as
`test -n "$(ls docs/architecture/*.md 2>/dev/null)"`.
`0004-architecture-synthesis.md` removes that directory — which 0001 never
forbade and 0004 argues for at length — so the criterion became permanently
unrunnable the moment the synthesis landed, and nothing detected it: `xt/run.sh`
does not execute decision criteria, so an unrunnable one is indistinguishable
from one nobody has run today.

The rule it was checking survives the move as `test -f docs/ARCHITECTURE.md`.
That is the shape to prefer: assert the property, not the shelf it currently
sits on. Where a path is genuinely the subject, say what makes it the subject,
so a later decision moving it can see what it is breaking.

0004 removes 0001's criterion on this rule's authority, as a defect repair
rather than an amendment — the same disposition the first constraint records
for `0002-worker-identity.md`. A criterion that should never have been written
that way is a defect in the decision rather than a position it took.

**And no criterion should re-run an expensive suite to read one line of its
output.** `git zhi verify` runs each criterion on its own, with `sh -c`, in an
order that changes with what was edited recently, so criteria share nothing.
The `issue-26-selection` milestone carried about thirty criteria shaped like
`sh t/execute-selection-walkthrough.sh 2>&1 | grep -q '^ok - <property>'`. Each
re-ran a ninety-second walkthrough, and verify spent about forty-five minutes
learning what one run already said.

A suite that exits non-zero on any failure and declares a plan — the number of
properties it judges, failing whenever it judges fewer — is one criterion:
`sh t/<suite>.sh`. A criterion about one property reads the test's source
instead, as `grep -q '<property>' t/<suite>.sh`: that is instant and shows the
property is tested, and the suite's own run shows it passes.

## Citing code from a decision

A decision names a symbol, never a line. `Graph.headForActor`, `ReadySet`, the
`no actionable issues for actor` error — each of those survives an edit above it
and can be found with a grep. `graph.go:439-444` decays the moment anything
shifts, and decays *silently*, because nothing reads a decision at build time.

**This matters most across a repository boundary.** A citation into git-zhi's
tree cannot be checked from here at all: `xt/run.sh` and `git zhi docs check`
observe this repository, so a line number pointing into another one has no check
anywhere. Three separate assess passes over `0002-worker-identity.md` found
stale git-zhi citations — one of them naming a call the function no longer
makes — a decision describing a codebase that had moved out from under it.

Where a claim is behavioural rather than structural, name the version it was
observed on, as in "Observed on 0.6.0". That tells a reader what to re-run
rather than what to re-read. `xt/run.sh` rejects a `file:line` citation under
`docs/decisions/`; the version marker stays convention, because nothing here can
verify another repository's behaviour.

## Simplified Technical English

Every file under `skills/` is written in Simplified Technical English
(ASD-STE100). A skill is read by an agent as instructions, and STE was made for
instructions that a reader must follow exactly. Its rules remove the ambiguity
that makes two readers do two different things.

Apply these rules to the prose:

- Write one instruction in each sentence. Use the imperative for an
  instruction: "Run the check", not "The check should be run". Do not use it for
  a description: "A failed read is retried" says what happens, and "Retry a
  failed read" gives an order.
- Keep a recommendation a recommendation. Where the text says "should", do not
  make it "must", and do not turn an example into a required list.
- Keep a procedural sentence to 20 words or fewer, and a descriptive sentence
  to 25 words or fewer.
- Use the active voice. Use the simple tenses: present, past and future.
- Give each paragraph one topic, in six sentences or fewer.
- Use a numbered list for steps that occur in sequence.
- Use one word for one meaning, and one meaning for each word. When a term has a
  name in git-zhi or in this repository, always use that name.
- Use words from the STE dictionary where it has one for the meaning. Where it
  has none, use a technical name or a technical verb, as STE permits.
- Keep the articles ("a", "the") and do not drop words to make a sentence
  shorter.
- Put a warning or a caution before the step it applies to, as a separate
  sentence that starts with **Warning** or **Caution**.

These do not change:

- Commands, flags, file paths, code spans and fenced blocks. They are technical
  names, and an agent runs them as written.
- Headings. Other files cite a step by its heading, so a renamed heading breaks
  a reference.
- Text quoted from git-zhi output. It is evidence and must match the binary.
- Frontmatter keys other than `description`.

A rewrite into STE must not change what a skill tells an agent to do. When a
sentence cannot be made STE without a loss of meaning, keep the meaning.

**Nothing checks STE mechanically.** Review reads for it, as it reads for any
other convention. The STE dictionary is not in this repository, so word choice
is the writer's judgment against it, not a check.

## Naming and prose

Names are evergreen: nothing is `new`, `improved` or `enhanced`, because what is
new today is old later. Comments describe the code as it stands, not how it got
there; the archive under `docs/decisions/` and `docs/postmortems/` carries the
history, and that is the only place tense belongs.
