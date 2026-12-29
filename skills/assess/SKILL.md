---
name: assess
description: Analyze a PRD against the existing codebase and chain to identify gaps, partial implementations, blocking architecture conflicts, and satisfied requirements
---

<!-- ABOUTME: Analyses a spec against the codebase and the chain, and writes the gap analysis. -->
<!-- ABOUTME: Runs to a fixed point through crochet:discernment; its acceptance is what refinement records. -->

## Prerequisites

Run `crochet:preflight` as the first step. It checks that git-zhi is available and reads the capabilities manifest. It returns a capabilities map, which the conditional skill delegation below uses.

# crochet:assess

This skill reads a PRD and analyses it against the existing codebase and the chain
state, to produce a gap analysis. The output feeds `crochet:refinement`. Blocking
items become prerequisite refactoring issues at the front of the chain.

**This gate produces the acceptance.** A decision is accepted when its assessment
reaches a fixed point. That is a round in which no blocking finding is held or
raised, from participants who did not author the decision. That is why you dispatch the
session and do not do it here. It is also why the result is written to an archive,
and not only shown and then lost.


## Trigger

`crochet:assess` is required before refinement. Run it when a user provides a PRD
file path. Run it when a user invokes it after brainstorming produces a spec, or
starts any structured feature development.

**It is not the only entry point.** Work can arrive at a later gate. For example,
a finished pull request enters at `crochet:review`. A gate backfills what is
missing and does not refuse to start, as
`docs/decisions/0003-acceptance-by-refinement.md` settles. This skill previously
said that no pipeline step should begin before assess had run. That forbids the
path that the protocol calls legal.

## Inputs

1. **PRD or spec file** — from Jama via MCP, from a file, or from stdin
2. **Codebase** — direct file access (source files, directory structure)
3. **Chain state** — `git zhi issue list --format json`, `git zhi milestone list --format json`
4. **Lineage data** — `git zhi issue show <id> --format json` for upstream context
5. **Git history** — `git log` for recent changes in relevant areas

## Process

### Step 0: Dispatch the session

**Delegate the session to `crochet:discernment`.** Pass the spec as the subject,
`docs/assessments/` as the destination of the minute, and who drafts. Its
participants run on the default model of discernment. It owns the rounds, the
dispatch, the recommendation contract and the minute.

**Name the blocking test in the dispatch brief**, so that participants classify
against it from round 1. The test is under "A finding about implementation is
answered by moving it" below.

**Composition and convergence are the arithmetic of this skill, not of the
user.** Decide here whether another round is owed, who sits in it, and whether to
add a fresh participant. Report the decision. Do not ask the user.
`crochet:discernment` gives the bound, the fixed-point test and the rule for a
round that raises something new. A question that the skill can answer from those
spends the attention of the user on the homework of the agent. One session put
four composition questions to its user, each with a recommendation, and the user
took each recommendation.

**Whether to stop before the bound is a decline, and a decline is the user's.** It
is a legal outcome, and you write it down. Do not stop the participants until the
minute records the outcome. A proposal to stop is not a stop. The same session
reaped four participants on its own proposal. Nobody then held six rounds of
findings.

Do no capability check. It ships in this plugin, so it is always present. The
conditional pattern is for superpowers and paad, which may not be installed. If
you guard a sibling behind it, the guard never passes. The fallback then becomes a
second implementation of the thing built once.

**Delegation is the job of the caller, not of a participant.** You can be reading
this as a dispatched participant, not as the agent that invokes assess. In that
case, the step above is not yours. Do the analysis that you were sent to do and
report it.

**An agent may not assess its own work.** You can ask the agent that shipped work
whether that work is the direction for the repository. The answer is yes, because
the work made the document and the code agree. The bar is authorship, not species:
another agent satisfies it, and a human is not required.

The composition rule itself lives in `crochet:discernment`, and this file does not
restate it. A restated rule makes two skills hold two slightly different rules.
This had already occurred: this file named the drafter specifically, where
discernment names any role that holds no view. The drafter is one such role, not
the only one. A rule that is worth stating twice will eventually be two rules.

**Who names the file.** The archive is keyed by milestone. In the nominal
position, no milestone exists yet, because the architect names it during
refinement. Thus name the file after the decision that you assess
(`docs/assessments/<NNNN>.md`). Refinement renames it to the milestone when it
creates one. A backfilled assessment, which runs when a milestone already exists,
uses the milestone name directly. That settles who names the assessment file when
the thing that keys it does not exist yet.

### Step 0.5: Spec Quality Validation


**If `paad:pushback` is available** (check preflight capabilities):
  Run `paad:pushback` on the PRD. Follow the skill. Do not reimplement it. Resolve or acknowledge all pushback findings before you continue. The user may choose to continue at any point. This is a quality gate, not a hard blocker.

**Otherwise:**
  Run these inline spec checks before you continue to the gap analysis:

  - **Contradictions** — Look for requirements that conflict with each other (e.g., "must be fast" and "must be fully synchronous with no caching"). Call out each one explicitly.
  - **Ambiguity** — Flag requirements with no measurable acceptance criteria. "Should be responsive" is not testable. "Must respond within 200ms at p95" is testable.
  - **Scope red flags** — Identify any requirement that implies an unnamed rewrite or replacement of an existing major subsystem. Unnamed means not stated as a deliberate refactor. Flag scope that looks unbounded or that quietly entails large unstated work.
  - **Missing error handling** — Note any flow described with no mention of failure modes. If the spec says "user submits form and sees confirmation" with no error path, flag it.
  - **Security surface** — Call out any requirement that expands the security attack surface without a threat model or constraints. This covers authentication, authorization, data storage, external input, and third-party integrations.

  Present the findings as a short, labeled list. They are advisory, not blocking, and the user may continue at any point. At the end, note that `paad` gives deeper analysis if installed: contradiction trees, requirement traceability, and structured pushback sessions.

### Step 1: Parse Requirements

Read the PRD and extract discrete requirements. Each requirement is a capability, constraint, or behavior that the system must have.

### Step 2: Analyze Codebase

For each requirement, search the codebase:

- **Grep for relevant types, functions, packages** that relate to the requirement
- **Read the code** to understand what exists and how it works
- **Check tests** to understand what they verify
- **Check git log** for recent changes in the relevant area

### Step 3: Classify Each Requirement

Assign each requirement to one of four categories:

- **Missing** — The capability does not exist in code. You found no relevant types, functions, or packages. This becomes a new issue in the chain.
- **Partial** — Code exists that does some of what is needed, but it requires extension. Identify what exists and what is missing. This becomes an enhancement issue.
- **Blocking** — Existing code or architecture conflicts with the requirement. Something must be refactored or removed before the requirement can be met. This becomes a prerequisite refactoring issue at the front of the chain.
- **Ready** — Code already satisfies the requirement. Point to the specific files and tests that show this.

### Step 4: Trace Lineage

For Partial and Blocking items, use chain lineage data to understand:
- Who built the existing code and why (from issue context and transitions)
- What decisions led to the current architecture (from milestone postmortems if available)
- What other code depends on the area that needs a change

### Step 5: Output

**Write the assessment to `docs/assessments/`, then present it.** An assessment
that exists only in conversation is lost at the first compaction or agent handoff.
This protocol instructs the orchestrator to compact between units of delivery.
Thus the record of the gate cannot live in the context that the orchestrator must
discard. `crochet:refinement` copies it into the milestone body. The archive file
stays, because the milestone body lives in one clone.

**The path is relative to the repository of the subject**, not to the place where
the assessing agent is pinned. If the directory is absent, create it, because
nothing else does.

**Then link it from `CONTRIBUTING.md`, in the same pass.** This is a step, not a
warning. If you write the assessment without the link, a green repository turns
red: `git zhi docs check` reports every file in `docs/assessments/` unreachable.
The first assessment that a repository ever writes is the one that breaks it, and
the fix is one line. If the repository has no `CONTRIBUTING.md` at all, say so and
stop. Do not invent one, because its absence is a larger finding than a missing
link.

(Before this, `docs check` will have reported "all files reachable from
`CONTRIBUTING.md`", whether or not such a file exists. That green is not
evidence.)

#### A finding about implementation is answered by moving it, not by specifying it

A decision says what must become true. The milestone says how. A finding can
concern fixture arithmetic, the wording of a check, or the mechanics of a
self-test. Answer that it belongs to the implementing issue. If the decision
already carries such material, **the finding is that it should not**.

This is the one rule that would have shortened the longest assessment on record.
Seven rounds ran over a decision that specified the fixture counts of its own
self-test. The findings of each round were correct, and each answer added
specification. The document doubled while it became more accurate. It doubled
because the findings were about material that should never have been in a
decision, and an answer where each finding landed compounded the original error.

**A decision that grows during its own assessment is the signal.** It does not
mean that the participants are thorough. It means that the gate reviews an
implementation.

This rule was in place when the #26 assessment ran eight rounds without
convergence, so a rule stated in prose was not enough. `crochet:discernment` now
supplies the mechanism. It classes each finding as blocking or residual, and
answers residuals in its ledger, never in the subject. For assessment, a finding
is **blocking** if one of these is true:
- It shows that the direction is wrong. The problem or the move can be wrong.
  The direction can also have a conflict with an accepted decision or the
  codebase that it cannot survive.
- It shows that the subject says something wrong, by the definition of a defect in
  discernment.

Each of these is a residual: how to implement it, an edge case not yet covered, a
missing test, a sharper sentence. Residuals are for refinement and chain-review,
which exist to answer exactly those.

A blocking *finding* is not the **Blocking** *requirement* of Step 3. Step 3 sorts
the requirements of the spec against the code. This rule sorts what participants
raise against the subject.

#### Every assessment ends with a recommendation

Give a recommendation of **reject, modify or accept**, with the findings behind
it, at the top of the file. `crochet:discernment` requires this contract of every
participant. It applies to each form below that you write. A positive statement is
better evidence than having run out of objections.

Record the revision that you assessed, so that a later reader knows what the
verdict was about.

#### The three axes

Every assessment answers these, with evidence:

1. **Codebase** — Does the spec align with the code as it stands?
2. **Architecture** — Does it align with the decisions in force?
3. **Direction** — Does it align with where the repository is going? The direction
   of crochet is to maximise the autonomy of agents that deliver software in
   collaboration with a human.

#### The cursory form

A **cursory** assessment answers the three axes explicitly, with evidence, and
does nothing else. It has no `paad:pushback` pass, no decomposition into blocking,
missing and partial, and no prerequisite order. Backfill produces it when a later
gate finds no assessment. It is not a lesser version of the full form.

#### The full form


Present the results grouped by category, the most critical first:

```
## Assessment: <PRD title>

**Recommendation: <reject | modify | accept>** — revision <sha>

### The three axes
1. **Codebase** — <does it align with the code as it stands, with evidence>
2. **Architecture** — <does it align with the decisions in force>
3. **Direction** — <does it align with where the repository is going>

### Blocking (must resolve first)
1. **<requirement>** — <what conflicts and why>
   Files: <paths>
   Lineage: built by <issue>, decision documented in <postmortem/ADR>
   Action: refactor <component> before proceeding

### Missing (new work)
1. **<requirement>** — <what doesn't exist>
   Suggested paths: <where new code should live>
   Dependencies: requires <blocking items> resolved first

### Partial (extend existing)
1. **<requirement>** — <what exists, what's missing>
   Files: <paths>
   Extension needed: <specific changes>

### Ready (already satisfied)
1. **<requirement>** — satisfied by <files/tests>
```

## Key Constraints

- **Read the actual code.** Do not guess from file names or directory structure. Open the files and understand what they do.
- **Every claim must cite evidence.** A search that found nothing must support "This is missing." For "This is partial", point to the specific file and explain what is missing.
- **Blocking items are prerequisites.** Resolve them before you address the missing or partial items. The output order reflects this dependency.
- A human can do this manually: read the PRD, grep the codebase, check `git log`, list the gaps. This skill executes the same process faster and more thoroughly.
