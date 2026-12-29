---
name: discernment
description: Internal convergence mechanism — dispatches independent participants over a subject, collects their findings and recommendations, repeats to a fixed point, and drafts the minute
user-invocable: false
---

<!-- ABOUTME: Internal skill that crochet:assess, crochet:chain-review and crochet:review invoke. -->
<!-- ABOUTME: Runs rounds of independent participants over a subject until no participant holds a blocking finding. -->

## Prerequisites

None. This skill dispatches agents and collects what they return. It invokes no
`git zhi` command, so it has no binary to check for. Its callers do, and they check
for the binary themselves.

# crochet:discernment

**Internal skill.** `crochet:assess`, `crochet:chain-review` and
`crochet:review` call it. It sets `user-invocable: false`, and users do not invoke it directly.

Each section below says whose job it is. Most of this file is for the caller.
The parts for the participant are "What a round produces" and the release rule in
step 3 of the loop. If you were dispatched into a session, read those two parts.
Skim the rest.

Three gates run the same loop:

1. Dispatch independent participants over a subject.
2. Collect findings and a recommendation from each participant.
3. Repeat until no participant holds a blocking finding.
4. Draft the outcome.

This is that loop. It is built once and has parameters, so that three separate
descriptions do not drift.

`docs/decisions/0003-acceptance-by-refinement.md` settles the policy that this
skill implements: who may sit, what blocks and who releases. This skill owns the
procedure.

## Inputs

*Caller-facing.*

| | |
|---|---|
| **subject** | what the participants judge — a decision, a chain, a diff |
| **participants** | the lenses or roles to dispatch |
| **model** | what the participants run on; `opus` when the caller names none |
| **prior rounds** | the findings already raised, and who raised them |
| **where the minute goes** | the caller's record — a path, or a milestone body |

**The caller supplies the destination, because each caller has a different one.**
`crochet:assess` writes to `docs/assessments/<milestone>.md`.
`crochet:chain-review` and `crochet:review` write a checklist entry into the
milestone body. A gate that leaves no trace cannot be a precondition for
anything. Thus a session that has no place for its minute has not finished.

**The caller also says who drafts.** The invoking agent is frequently the
author. For `crochet:assess`, it is usually the author's own session. A drafter
that holds a view is a participant, and then the count of independent judgments
is wrong. Either dispatch the drafter as its own subagent, or name an existing
participant as drafter. In the second case, accept that you no longer count that
participant as independent. Do not leave this choice implicit.

`crochet:assess` passes a decision. `crochet:chain-review` passes a chain with
its coverage and plan-quality lenses. `crochet:review` passes `pu...HEAD` with
its code-review lenses.

## Who sits

*Caller-facing — this is dispatch policy. A participant does not act on it.*

**Dispatch participants to fresh subagents on the model that the caller names,
never to forks.** Name the model when you first spawn each participant. A resumed
participant keeps the model that you spawned it on, because resume takes no model.
A participant is judgment. A participant that you spawn with the model unset runs
on the model of the caller's session, whatever it is.

A fork inherits the context of the orchestrator. Thus it carries the reasoning
that produced the work, and it reaches the same conclusions by a different route.
Independence of actor without independence of context gives nothing.

**Participants persist across rounds. Resume them by name.** Only the
participant that raised a finding may release it. If a round replaced its
participants, nobody could release the findings of the previous round. The fixed
point would then be unreachable by construction. When participants are
added, add them. Never substitute them.

**The author may sit and may not be the only voice.** At least one participant
must be neither the author nor a role that holds no view. A session of the author
and a note-taker satisfies a looser rule, but it contains no assessment at all.

Nothing tracks who did not participate. You dispatch the participants, so a
participant that does not report is a failed dispatch, not a silent abstention.

**The caller must detect a dispatch that does not return.** This skill said so
before, but it gave no way to do it. "Collect every participant before drafting"
and "never infer a release" are both correct, and both have no limit. The limit of
the loop counts rounds, not time. Thus a caller that waits for a participant that
will never report waits forever.

Thus, **if a participant does not return, say so and continue without it.**
Record in the minute which participants you dispatched and which reported. Record
that the round ran short. A round with a missing participant is a weaker round.
The minute says which participant was missing. That is a finding about the
session, not a reason to abandon it.

**Stop the failed dispatch at the same time.** In the caller's task list, a
failed dispatch that nobody stopped looks the same as one that still works. One
stalled for thirty-nine minutes before the human found it.

**A finding outlives its raiser.** Only the raiser may release a finding, which
assumes that raisers persist. They do not. In one session, two of six participants
died of infrastructure failures and four were stopped. Nobody held any finding
that they had raised, and the fixed point was unreachable by construction.

Thus a finding whose raiser is gone is neither held nor released. The minute
marks it `raiser absent`. A present participant may **re-derive it from its
recorded consequence and evidence**:

- If the consequence still follows, the participant raises it again.
- If the consequence does not follow, the participant records `not reproduced at <revision>`.

Nobody inherits the finding as settled, and nobody discharges it by assertion.
"One held objection means not yet" means that a participant in the room holds it.

**Caution:** To stop a participant that holds an open finding is a destructive
act. Confirm with the human first, and record the stop.

**If only the caller can administer a lens, that is a legal outcome and not a
failure**, if you label it. Load the taxonomy of the lens. Apply it in a pass of
its own. Record that it ran inline and was not dispatched. The independence is
weaker, because a lens that the caller's reasoning primes stops its search sooner.
The label keeps the record honest.

This is not hypothetical. Three review attempts on one branch dispatched
specialists that never returned. Two attempts stalled while they waited. The third
produced findings only after it fell back to sequential inline passes. The
fallback found a critical defect that the dispatched attempts never reached.

## What a round produces

*Participant-facing. If you were dispatched into a session, this section and the release rule in The loop are your task. The rest describes the job of the caller.*

End with a **recommendation — reject, modify or accept** — and the findings
behind it. A recommendation is a positive statement. It is better evidence than
the fact that you have no more objections.

You may **stand aside** instead of blocking. The minute records the concern with
its grounds, and the decision proceeds. **One held objection means not yet.**
Nobody counts votes, and a majority is not an outcome.

**Declare every finding blocking or residual when you raise it.** This applies
the standing-aside to one finding:

- **Blocking:** if the subject proceeds as it stands, it is the wrong thing to
  do. It is why you would recommend reject or modify.
- **Residual:** it is true and worth a record, but it does not change whether the
  subject should proceed. Examples: an edge case to handle, a wording to
  tighten, a test to add.

**Class a defect in what the subject asserts as blocking**, however small its
fix. Such a defect is one of these:

- a claim that is false;
- two parts that contradict each other;
- a criterion that cannot pass, or that passes before its work exists;
- a step that loops, strands work, or does the wrong thing when an agent follows
  it literally.

A residual is something that the subject does not yet say. A defect is something
that it says wrongly. This matters most for a decision. A decision freezes at
acceptance, and it carries a defect that was filed as a residual into its
accepted text. The raiser may still stand aside on a defect, as any participant
may on any objection. Do that explicitly and record the grounds. Never do it by
calling the defect a residual.

A residual goes in the ledger. Whatever implements the subject receives it. It
holds no round open. If you are not sure, ask whether you would stand aside on it
alone. If you would, it is a residual.

**Every resumed participant reads every residual row each round**, not only its
own. It **promotes** each row that it judges blocking, and gives its grounds. The
promoter then holds the promoted finding. Only the promoter releases it or demotes
it again. Only the raiser may demote a finding that nobody has promoted.

This duty catches a wrong classification. In the #26 review, the lenses of round 1
held a tokenless restart step only as a residual. An agent that followed the step
literally stranded the issue that it restarted. Only the fresh reader of round 2,
who raised it independently as a bar, stopped it from shipping.

## The dispatch brief

*Caller-facing — the caller writes it, a participant receives it.*

**Name the likely blind spot of the author.** A participant that you tell only
what to review finds what is wrong. A participant that you tell where the author
is likely blind finds what the author cannot see. Say who wrote the subject and
what failure to look for. That one sentence makes a first-round finding available
in a first round.

**Say what changed since the participant last looked.** Give it as a diff, not as
a description. A summary that you write from memory reports edits that did not
occur.

**Tell participants to re-derive from the live subject, never from the message
that describes it.** This rule still works when the other two fail, because it asks
nothing of the party that has the most context and the least reason to doubt
itself. A participant names the revision that it read.

**Tell them that a round airs views and does not decide.** The first round is a
threshing session. Participants state their views openly, including views that do
not reconcile, with no pressure to converge.

**Say how to report, because the channel truncates.** A participant sends its
report to the caller with `SendMessage`, in one message of less than ten thousand
characters. As an alternative, it writes the report to a file and sends the path.
A report that stays as the final text of the participant is cut at approximately
four thousand nine hundred characters.

In one session, seventeen of twenty-seven reports arrived truncated. The caller
sent thirteen messages that asked for the tails, against ten substantive round
messages. **Recovery traffic exceeded review traffic.** The two participants that
died did so while they emitted a long report as final text. The one participant
that used `SendMessage` was never truncated.

A report that arrives truncated is a failed delivery, not a short report.

## The loop

*Caller-facing, except the release rule of step 3, which is for the participant.*

1. Dispatch the participants with the brief above.
2. Collect findings and recommendations.
3. The author responds. **Only the raiser releases its own finding.** To ask
   whether a resolution is sufficient is, in all but name, a view on the subject.
   Thus the drafter asks and the participant answers.

   **A resumed participant verifies. It does not re-derive.** We observed this,
   and did not assume it. The participant reads the file again, runs the commands
   again, and checks them against the bars that it set last round. But its
   findings are already in its context, and it uses them as a checklist. This has
   three consequences. Tell a participant all three:

   - **You are biased toward finding your own bar met.** You want a bar that you
     wrote to have been cleared. Say so when you release against one.
   - **Hunt for what the change broke, not only for what it fixed.** To confirm
     the fix is pattern-matching. A fixture that targets the *new* failure modes
     of the revision separates verification from assent.
   - **Read again what did not change, on its own terms.** A paragraph that is
     byte-identical in the diff looks like it needs no second read. That is
     exactly where coasting occurs. The most common way that a live objection
     disappears without examination is a release because an *earlier* finding
     was fixed.

   There are six techniques. Each one caught something in the session that
   produced this section:

   - **Read the diff last.** A diff tells you where to look. If you read it first,
     the author chooses what you examine. Read the subject, run the checks, then
     read the diff.
   - **Carry definitions forward, never conclusions.** Your notes are for what
     you found and the bar that you set. Every claim about the current revision
     comes from this round.
   - **You have not earned a result that you did not bracket.** This holds in both
     directions. A check that fails today can fail for the reason that you think,
     or because it is malformed. A check that passes today can pass for the reason
     that you think, or because the thing that it examined was not there. Construct
     the case that makes it pass and the case that makes it fail. Without both, a
     red is only a red and a green is worth less.

     **The input that fools you is the one that nobody listed.** We observed three
     in one day, and none of them was the logic of the check itself. `grep` case
     sensitivity turned a criterion red on code that worked. A stale binary on
     `$PATH` kept a test suite green for years on a rule that it could not
     enforce. A `2>&1` in the observer's own command turned clean output into a
     defect report against the tool that produced it. Before you trust a result,
     say what, other than the subject, could have produced it: the redirection,
     the environment, the version, the empty set.
   - **What landed near your bar is not your bar.** A change near the place where
     you asked for something is not the thing that you asked for. Score it against
     what you wrote. Then say separately whether what arrived is better.
   - **Before you look at whether a fix landed, say what it would have to *also*
     change.** This guards the one thing that measurably gets worse with each
     round. It is not effort. It is the reflex to match a paragraph against a
     stored finding and discharge it. A participant in its third round reported
     that this reflex was "measurably stronger than it was in round two". At the same time, it did *more*
     work than the round before. A prediction of the blast radius first is
     what stops a paragraph that looks correct from closing a finding whose other half is not
     changed.
   - **Attack the findings that you already released.** The other degradation is
     narrowing. Nobody defends a released finding, so the attention of the round
     narrows to the delta and what the delta broke. A participant put it exactly:
     "if this revision had quietly regressed [the fixed criterion], I would have
     caught it only by luck." A release retires the objection, not the fixture.
     Run again what proved the fix, every round.
4. Repeat from 1 with the participants resumed, until a round in which all of
   these are true:
   - no participant holds a blocking finding;
   - nobody raised a new blocking finding, and this includes the fresh reader;
   - every resumed participant read the residual rows and promoted none.

   Residuals do not count against that. A round that raises only residuals, and
   promotes none, has converged. **The earliest round in which a session can
   converge is round two.** The classifications of round one get a cross-check
   only after you resume the participants.

   **From round two, every round includes at least one participant that reads the
   current subject without the prior findings.** A fixed point that only verifiers
   reach is not a fixed point. Resumed participants verify against the bars that
   they set. A defect that came in after their last pass, and that the diff does
   not touch, is invisible to all of them at once. Resumed participants also
   declare what they did not examine again.

   **The job of the fresh reader is to find a blocker, not to find something.** A
   first-time reader of a subject of any size finds something. Thus, while a fresh
   reader sits in each round, a test of "nothing new" is never met. The minute
   records the residuals of the fresh reader, and they hold nothing open.

**The subject holds still for the duration of a round.** A change under a
participant invalidates the answer that you ask for. It makes findings stale and
not wrong.

**The author holds still between rounds too**, and this is harder. An edit
between rounds answers a recorded **blocking** finding and names which one. An
edit that answers nothing waits until the next round asks for it. **A residual
never adds to the subject.** Answer it in the ledger, or move material out of the
subject into the ledger.

The one exception is `crochet:review`. Its subject is a delivery, and you may fix
a residual there. That fix is then part of the subject of the next round.

Before the drafter dispatches again, it compares the diff of the subject against
the findings that the diff claims to answer. It refuses a round whose diff grew
the subject beyond what its blocking findings asked for. In `crochet:review`, it
refuses a round whose diff grew the subject beyond what its blocking findings and
residual fixes asked for.

That guard formerly refused any growth at all. Every answer that adds text grows
the subject, so in practice nobody applied the guard. In the #26 assessment it
was in force and nobody refused a round. Every edit named a finding, and the
subject still grew from 152 to 264 lines in four rounds. The findings per round
were 13, 20, 31, 20, 19, 23, 15 and 15. The session ended at the bound and did not
converge. Each added line was new ground for the findings of the next round. A
limit of additions to blocking findings makes the guard one that a drafter can
apply.

Without that guard, the loop stops its review of the subject and starts a review
of the repairs. One assessment answered twenty-four first-round findings with a
diff of +249/−62 on a document of two hundred lines. Every finding of every later
round landed in lines that did not exist in the round before.

**Run a criterion against a tree where its work is done, not only against the
tree as it is.** A criterion that passes before its work and a criterion that can
never pass are the same defect with the sign flipped. Only the first announces
itself, because it exits 0 the moment that you run it. The second exits non-zero,
which is exactly what a correct red looks like on day one. Thus a run tells you
nothing. The defect stays hidden until someone does the work and sees that the
criterion stays red. That person then has to guess whether the work or the
criterion is wrong.

For a criterion in the shape of a grep, the check costs two copies and an edit.
One session found ten criteria that passed before their work, and never asked
whether a criterion could pass at all. The criterion that nearly shipped
unsatisfiable was the one whose strings were in prose that other sentences in the
same file also touched.

**When a finding is about the behaviour of a tool, answer it with a measurement
in a scratch repository that varies one input.** Record the command and its
output. Do not answer with a new wording of the claim. One claim about
`git zhi docs health` was wrong in four successive revisions across seven rounds.
People had measured it eleven times, always in the live repository, where several
inputs varied at once, and each correction edited the prose. A participant settled
it in seven minutes with eight scratch repositories that varied one field.

To grep the document for the old wording is not this check. Someone tried it, and
the claim that it guarded was still wrong.

**The loop has a bound, and the bound is not three.** The two sessions on record
that produced this skill took five rounds and four: the assessment of 0003, and
the chain-review of the milestone that implements it. A bound of three would have
declared both non-convergent, and nobody would ever have accepted 0003.

Thus, **set the bound at eight rounds**, and report non-convergence. Do not spin.
A loop that will not converge is itself a finding about the subject. The bound
makes that finding arrive. It does not hurry agreement.

A session that still raises blocking findings after round three should say so in
its minute. That usually means that the subject answers a wider question than the
one that was asked.

Do not copy the number of `crochet:execute`. It bounds two different things: ten
passes for its inner convergence, and three reopen cycles for its outer gate.
Neither is this loop. A round here is a full dispatch of every participant. That
is far more expensive than a reopen and far cheaper than an error.

## The minute

*Drafter-facing.*

**The minute is a ledger first and a narrative second.** Use one row for each
finding:

| id | raiser | round | blocking or residual | section of the subject | consequence if it ships | evidence | status | revision |

Prose may follow. The brief of a round to a resumed participant is the diff and
the ledger. Read convergence from this table: no row is both blocking and held.

The table makes the rest work. A finding that is a row survives its raiser, so
`raiser absent` is a status and not a dead end. Rebuttals have a place that is not
the subject, so the subject stops absorbing its own review. Also, you read two
facts from the table, and the drafter does not assert them afterwards: where the
findings came from, and whether they cluster in one section. A cluster is the
signal that one part of the subject carries the whole argument.

A minute that is written as narrative hides all three. One ran to six hundred
lines of prose and was written in arrears. The drafter composed its table of
findings by origin at the end, from memory.

The drafter also records these items for the round:

- each participant, what it raised, and what it says remains;
- **block or standing-aside as the participant declared it**, never inferred,
  with the grounds of a standing-aside written down;
- the outcome: unity, another round owed, a decline, or irreconcilable views.

**The drafter does not decide the outcome — the participants confirm the
minute.** The drafter holds no opinion on the subject, raises no finding, and
never becomes another participant.

Where views did not reconcile, the minute records them. It does not force
agreement or leave a silent deadlock. That is a legitimate outcome: the subject
does not proceed, and the reasons are on the record and not in the memory of a
person.

## Constraints

*Caller- and drafter-facing.*

- **Judge nothing as the drafter.** When the drafting role forms a view on the
  subject, it becomes a participant, and the count of independent judgments is
  wrong.
- **Never infer a release.** A participant that has not answered has not
  released.
- **Do not tally recommendations.** Report that objections are outstanding or
  that none are. Never report that most participants were content.
- **A round is a round.** Collect every participant before you draft. A minute
  that you write from the first reply is a summary, not a census.
