---
name: review
description: Pipeline gate between execute and postmortem — runs coverage and code-quality lenses over the unit of delivery's diff, to a bounded fixed point
---

<!-- ABOUTME: Pipeline gate skill that runs between crochet:execute and crochet:postmortem. -->
<!-- ABOUTME: Reviews the milestone's branch diff against the decision that authorised it. -->

## Prerequisites

Run `crochet:preflight` as the first step. It checks that git-zhi is available. It returns the capabilities map, which the conditional dispatch below uses.

# crochet:review

This pipeline gate runs after `crochet:execute` finishes and before
`crochet:postmortem`. It reviews the **unit of delivery** against the decision
that authorised it.

```
crochet:execute → crochet:review → crochet:postmortem
```

Nothing else does this. PAAD review runs inside execute, for each issue, which is
the unit of work. Nothing else looks at the milestone's diff as a whole. "Did the
checks pass" is one question. "Did we build what the decision said, and is the
result sound" is a different question.

## Invocation

```
crochet:review <milestone>
```

## Step 0: Refuse to review nothing

**Resolve the base branch. Do not assume it.** Crochet is installed into other
repositories, where the default is usually `main`. This skill hardcoded `pu`,
which is crochet's own default. Thus, everywhere else, `git diff pu...HEAD` wrote
`fatal: ambiguous argument 'pu'` to stderr and nothing to stdout. The rule below
read that as a branch with nothing to review.

```bash
BASE=$(git symbolic-ref --quiet --short refs/remotes/origin/HEAD 2>/dev/null)
BASE=${BASE#origin/}
for b in "$BASE" main master trunk pu; do
    [ -n "$b" ] && git rev-parse --verify --quiet "$b^{commit}" >/dev/null && { BASE=$b; break; }
done
git rev-parse --verify --quiet "$BASE^{commit}" >/dev/null ||
    { echo "cannot resolve a base branch"; exit 1; }
git diff --stat "$BASE...HEAD"
```

**Key the guard on the exit status, never on empty output.** An unresolvable ref
and a branch with nothing on it give the same blank stdout. Only one of them
means "nothing to review". First verify that the base resolves. Then read the
diff.

**If the diff is empty, stop and say so.** Do not continue to the lenses.

The gate cannot do without this one guard. A base that resolves to the current
branch gives empty output and exit 0. Thus, without this check, each downstream
step runs normally over nothing and reports a clean pass. In the output, a review
of the empty set looks the same as a review that found a branch sound. The first
review is worthless. `paad:agentic-review` guards this explicitly, which includes
the exit-status half. This skill cited that half and then did not do it.

Every command below uses `$BASE`, the base that you resolve here. Never write
`pu` in its place.

**If no milestone was named**, resolve the active one as `crochet:execute` does.
Run `git zhi milestone list --format json`. Take the milestone whose state is neither
`completed` nor `stopped`. Stop only if that result is *ambiguous*. A review of a delivery must
know which delivery it is. But you can usually derive the name, so it is not
missing. An empty result is the finished-pull-request path below, not a reason to
stop.

**A defect in a sibling file is not a reason to stop.** Report it and continue. A stop
would leave the only entry point to a mandatory gate unable to run unattended.

**If preflight reported that there is no chain**, believe it. Then continue,
because this gate exists for that entry path. It is not a reason to refuse.

`docs/decisions/0003-acceptance-by-refinement.md` settles it: code arrives fully
formed, "entry is at review", and "a chain is not backfilled". Thus, on this path,
the absence of a chain is the normal state, not a fault. A finished pull request
enters at this mandatory gate. A stop here would mean that the gate could never
run for it.

You can derive the subject without a chain. `$BASE...HEAD` is the branch diff, and
it needs no milestone. A chain would have supplied the destination of the minute.
`crochet:discernment` requires a destination, because a gate that leaves no trace
cannot be a precondition for anything. Thus, on this path, **write the minute to
`docs/assessments/<branch>.md`**, not into a milestone body. On this path the
assessment is backfilled in any case, and the two belong in one place.

Stop only when the state of the chain is *contradictory*. That means the command
line names a milestone that does not exist, or several milestones are active. In
those cases it is not clear which delivery is under review. "Nothing to review" is
a different condition. The base-resolution guard in Step 0 above already catches
it.

## Step 1: The subject is the branch diff

```bash
git diff "$BASE...HEAD"
```

A milestone is a unit of delivery. A unit of delivery is a pull request. The diff
of a pull request is its branch diff. A reviewer looks at that diff. It includes
each commit on the branch, whether or not anything recorded the commit.

git-zhi carries a narrower signal: the `sessions[]` of each issue records
`start_sha`, `end_sha` and a commit count. But that is a range for each execution
session, not a diff for each delivery. It also attributes only what ran through
the dispatch of execute. A collection of commits by `Implements:` trailer is worse
still. It inherits the soft spot of the trailer. It misses the untrailered
commits, which are the ones most worth a catch.

## Step 2: The lenses

The two lenses are ordinary skills. Use the usual conditional pattern to reach
them.

**Coverage — does the diff cover the decision?**

Find the decision from the `Implements:` trailers of the **commits**. A milestone
has no trailers, only a free-markdown body. An earlier draft of this skill said
otherwise.

```bash
git log "$BASE..HEAD" --format='%(trailers:key=Implements,valueonly)' | tr -d ' ' | sort -u
```

If that command gives nothing, the delivery cites no decision, and that is itself
a finding. Then read the decision. Check its acceptance criteria against what was
built. When refinement carries the criteria across, they live on the milestone. On
a milestone refined before that, read them directly from the decision document.

**Then read the live documents against the diff.** 0001 wrote the doc-first rule,
and no gate has ever enforced it. This step is where it is enforced.

**A document is live when `CLAUDE.md` imports it, and `CLAUDE.md` is itself in
the set.** It is important to name this door explicitly, because each other test
excludes it. It imports nothing of itself and carries no `covers:`. It is outside
`docs/`, where `docs health` cannot see it. It is also the one live document in
this repository with recorded drift. Thus a lens that could not read it would miss
the only failure of doc-first on record.

```bash
sed -n 's/^@//p' CLAUDE.md
```

For each of those documents whose `covers:` paths the diff touches,
**read the document against the diff**. Read `CLAUDE.md` on every diff, with no
`covers:` trigger. It is the door to the others, not a fourth document, and it
gets no frontmatter to trigger on.

**A finding requires one of two things.** The diff **falsifies a claim** that the
document makes. Or the diff completes work that the document **describes as
pending**. An enumeration that the change makes incomplete is a falsified claim.
For example, a document lists four things and the branch adds a fifth. The list is
then false, although each word of it still reads true.

**The quiet case is the common case and is not a finding.** Each live document
covers `skills`, so this check fires on nearly every branch and usually finds
nothing. The diff can touch a covered path where the document claimed nothing.
That is **not a finding**. When this occurs, say so in the minute. People ignore a
trigger that fires on everything, as they ignore one that fires on nothing. A
record of the quiet outcome, instead of an omission, stops that.

**This does not climb the enforcement ladder.** A step in a skill file is an
instruction that an agent follows. That is the same rung as the prose statements
of doc-first that it backs. 0001 concedes that no mechanical check is available
for this rule, and nothing here makes one available. What changes is who holds the
obligation, and when. The obligation moves from each author who must remember it
to one gate that asks.

**Quality — is the code sound?**

**Availability is not the only question. A lens can be present and still not
run.** These arms were keyed only on availability, and the case that actually
occurs matched neither arm. `paad:agentic-review` is installed, but it refuses a
session with substantive history. Steps 0 and 1 make sure that this session has
some history. A gate can then complete with no quality lens run at all, and still
report a pass. That is the review of the empty set that Step 0 prevents, one level
up in the same file.

Thus each lens has three outcomes, and the minute names which one occurred.

**If `paad:agentic-review` is available:**
  Dispatch it to a fresh session on `opus`. Do not use this session, which it will refuse.
**If it is available and declines, or its specialists do not return:**
  Load its taxonomy. Run its lenses yourself, **sequentially**, one at a time.
  Record the result as inline, not dispatched. This is a legal outcome
  and a weaker one. On this repository's own branch it is also the only outcome
  that ever produced findings.
**If it is absent:**
  Read the diff inline for debt, security and coverage gaps, and say so.

**If `ponytail:ponytail-review` is available:**
  Dispatch it on `opus`. It exists for the over-engineering lens.
**If it declines or does not return:**
  Apply it inline and label it inline.
**If it is absent:**
  Skip it and say so in the minute.

**A lens that declined is a gap in the review, not a pass.** For each lens, say
which of the three outcomes occurred. That is the difference between one lens that
looks and two.

## Step 3: Run to a bounded fixed point

**Delegate the convergence to `crochet:discernment`.** Pass the branch diff as the
subject. Pass the lenses above as participants. Pass the milestone body as the
destination of the minute. On the no-chain path in Step 0, pass
`docs/assessments/<branch>.md` instead.

Do no capability check. It ships in this plugin, so within one release it is
present with this skill or absent with it. The conditional pattern above is for
`paad:` and `ponytail:`, which vary independently.

**Across releases that is not true**, and a walkthrough showed it. `discernment`
exists in the checkout and in neither installed cache. Thus an agent that runs the
installed plugin, while this file is newer, cannot resolve the delegation. That is
the cache-versus-checkout hazard that
`docs/contributing/development-workflow.md` names. The fix is the release
discipline there, not a capability check that cannot pass. That discipline bumps
the plugin version and the version in the marketplace, and then confirms what
was actually installed.

A single pass reports what one look caught. A fixed point reports that no further
blocking finding is visible. **`crochet:discernment` owns the bound.** Do not
restate it here, because a restated parameter of a callee drifts.

## Step 4: Verify the milestone's acceptance criteria

The criteria of the decision are the criteria of the milestone. Run them and
record which ones pass.

**`git zhi verify <milestone>` runs the milestone body's criteria itself.** They
appear in their own `Milestone Acceptance Criteria:` section above the issue rows.
Thus run the command. Do not extract the criteria by hand. `--dry-run` lists what
would run, across every issue, whatever its state.

`crochet:preflight` reports the installed version against the declared floor. It
warns and does not block. Thus a reviewer on an older binary gets a warning and is
not stopped. Read the warning before you trust what `verify` extracted.

**The body's heading must be exactly `## Acceptance Criteria`.** The extractor
uses the same parser as for an issue body. Thus a milestone headed
`## Milestone Acceptance Criteria` gives nothing: no rows, no warning, and
`verify` reports that it extracted nothing. The trap is that the *output* header
reads `Milestone Acceptance Criteria:`, so the wrong guess is the natural one.

**Confirm that it ran, not only that it exited 0.** A milestone body with no
paren-wrapped command gives nothing to run. A `verify` that extracted nothing is not
evidence that the criteria of the milestone passed. Read the count. The body of `rfc-0003` has
no such section. Thus, on the very milestone that introduced this step, the step
finds nothing at the milestone level.

## Step 5: Record the outcome

Write a checklist entry into the milestone body. On the no-chain path in Step 0,
write it into `docs/assessments/<branch>.md` instead. It carries **when the gate was
satisfied, by whom, and whether it was backfilled**. A derived signal cannot
supply these three fields. A trailer shows that execute ran. It cannot show
whether review backfilled or ran in place.

**Write `state: accepted` into the decision when this gate backfilled the
assessment.** On the finished-pull-request path, no chain is built and refinement
never runs, so nothing else records the acceptance. `xt/run.sh` would then report
the `Implements:` commits of the decision as a skipped gate. It would fire on a
path that the protocol calls legal.

A checklist entry can disagree with its derived signal: ticked but underivable, or
derivable but unticked. That disagreement is itself a finding.

## Key Constraints

- **User-invocable.** Text after `/crochet:review` reaches this skill as its arguments.
- **Delegate, never reimplement.** The lenses hold the checking logic. This skill
  orchestrates them.
- **Put both lenses every time.** When one lens produces findings, do not skip the
  other. But a lens may *decline*. `paad:agentic-review` refuses a session with
  substantive history, and a repository with no determinable default branch. It
  also refuses a branch that is itself the default. Record which lenses ran, which
  declined, and on what grounds. A declined lens is a gap in the review, not a
  pass. To say so is the difference between one lens that looks and two.
- **To delegate and to dispatch are different acts, and the difference is the
  whole point.** A lens invoked through the Skill tool loads its instructions into
  *this* context. The lens is then you, with its taxonomy. A dispatch sends the
  subject to an agent that has not read your reasoning. Independence requires the
  dispatch. Where you can only delegate a lens, say so in the minute. A
  self-administered lens is evidence of a different and weaker kind.
- **The reviewer is not the author.** Where the branch is the reviewer's own work,
  dispatch the lenses to fresh subagents. Do not read the diff inline. The
  composition rule in `docs/decisions/0003-acceptance-by-refinement.md` applies to
  this gate as much as to assessment.
