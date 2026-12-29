---
name: chain-review
description: Pipeline gate between refinement and execute. It runs alignment (coverage) and pushback (plan quality) against the refined issue chain
---
<!-- ABOUTME: Pipeline gate skill that runs between crochet:refinement and crochet:execute. -->
<!-- ABOUTME: Runs alignment (coverage lens) and pushback (plan quality lens) against a refined issue chain. -->

# crochet:chain-review

This pipeline gate runs after `crochet:refinement` produces a chain and before `crochet:execute` starts work. It verifies that the chain covers the PRD (alignment) and meets plan quality standards (pushback). Both lenses must pass before the chain moves to execution, unless the user decides to proceed with findings open (Step 3). Step 4 records that decision.

## Position in Pipeline

```
crochet:refinement → crochet:chain-review → crochet:execute
```

chain-review receives the milestone and the spec file that refinement produced. It runs two internal skills against that output. It shows their findings to the user before execution starts.

## Invocation

```
crochet:chain-review <milestone> <spec-file>
```

- `<milestone>` — the milestone name or ID that refinement produced
- `<spec-file>` — the PRD or spec file that refinement used as input

## Step 1: Preflight

Run `crochet:preflight` as the first step. It checks git-zhi availability and returns the capabilities map. Step 2 uses this map for conditional dispatch.

## Step 2: Run the Lenses

chain-review runs two internal skills:

- **crochet:alignment** — the coverage lens. It verifies that the refinement output covers the PRD completely, without scope creep. When `paad:alignment` is available, pass `paad` as its third argument. Requirements coverage and scope then come from Step 2.6, and the lens runs only the checks that a document cannot show.
- **crochet:pushback** — the plan quality lens. It reviews the issue chain for sizing problems, missing QA tasks, dependency cycles, critical chain issues, untestable acceptance criteria, and ACs whose commands git zhi verify cannot execute.

**If `dispatching-parallel-agents` is available** (check preflight capabilities):
  Dispatch alignment and pushback as concurrent agents, each on `opus`. Collect both result sets before you go to Step 2.5.

**Otherwise:**
  Run alignment and pushback in sequence: alignment first, then pushback. Collect both result sets before you go to Step 2.5.

## Step 2.5: AC-command executability (mechanical dry-run)

The verify gate that `milestone edit --state complete` runs will execute the
paren-wrapped command of each AC. Before the chain gets to execution, confirm
mechanically that those commands are extractable and runnable. Do not rely only
on the judgment of the pushback lens. This prevents a false "regression" from a
non-runnable AC span that blocks a completed milestone at the finish.

Run the gate's own extractor in list-only mode:

```bash
git-zhi verify <milestone> --dry-run
```

Cross-check the listed commands against the chain:

- **Rows labelled `milestone body` belong to no issue.** The extractor also reads
  the milestone body. Those rows are the decision's own criteria, not the
  criteria of an issue. Check them as commands: the runnability rule below applies.
  Do not count them against an issue when you apply the next rule. When you flag
  a non-runnable body span, name the milestone, because there is no issue to name.
- **Every done-able issue has ≥1 extracted command.** If an issue produces no
  command from `--dry-run`, it has no paren-wrapped AC. It will be "unverifiable"
  at completion. Flag it.
- **No extracted command is a non-runnable span.** A non-runnable span is a placeholder (`t/<name>.t`,
  `<verification command>`), a bare word (`gate`), or a code fragment
  (`sub foo { }`, `if ($c) {...}`). These fail as invalid shell and become false
  "regressions". Flag each one, and name the issue and the bad span.

Add these findings to the pushback findings (check 6). This step is a mechanical
confirmation of what the pushback lens flags when it reads. Run both, because the
dry-run finds what a prose read can miss.

## Step 2.6: The chain as a document, for `paad:alignment`

**If `paad:alignment` is available** (check preflight capabilities), render the
chain and run the skill here, in this session. It waits for the user between
findings, so a dispatched agent would stop at its first question.

```bash
doc=$(mktemp -t chain-XXXXXX.md)
git zhi milestone show <milestone> --format markdown > "$doc"
```

Then invoke `paad:alignment <spec-file> "$doc"`. The spec is the intent
document, and the rendered chain is the action document. Each issue is one
section under a `<!-- zhi:issue <id> -->` marker.

**The rendered chain is a copy.** A change to it changes nothing in the chain. Thus:

- When `paad:alignment` asks whether to update the documents or write a report,
  answer **write a report**. Make each change that the user agrees to through the
  `git zhi` CLI, as for any other finding here.
- When it offers to rewrite tasks in red/green/refactor form, answer **write to
  a new file**. That file is advisory, and you never apply it to the chain.
  `git zhi verify` runs the acceptance criteria from refinement, and a rewritten
  body could break their format.

Its report, under `paad/alignment-reviews/`, gives the requirements-coverage and
scope findings of the coverage lens. Carry them into Step 3 together with the
findings of crochet:alignment.

**Otherwise:** skip this step. crochet:alignment runs all of its checks inline.

## Step 3: Present Findings

Present the findings from both lenses together, grouped by lens. For each finding, show the issue ID, the problem with specific evidence, and the suggested action.

When both lenses produce no findings, tell the user that the chain is ready for execution. Suggest that the user runs `crochet:execute`.

When a lens produces findings, present them and stop. Do not go to execution until the user decides how to handle the findings. The user can address them first, or continue without changes.

## Step 4: Record the outcome

Write a checklist entry into the milestone body. The entry records **when the
gate was satisfied, by whom, and whether it was backfilled**. When the user
continues to execution with findings open, the entry also names each open
finding. An unrecorded skip cannot be told apart from a gate that was forgotten.
No derived signal
can supply these three fields. The existence of the chain shows that refinement
ran. It cannot show that chain-review ran, and even less that it ran after the fact.

The entry dies with the chain, and that is correct, not a compromise. A chain
that was torn down and rebuilt was never reviewed. A verdict that survived the
teardown would certify work that nobody examined.

**Where a checklist entry disagrees with its derived signal, that disagreement is
itself a finding.** The entry can be ticked but underivable, or derivable but unticked.

**Delegate the convergence to `crochet:discernment`.** Pass the chain as the
subject, the two lenses as participants, and the milestone body as the location
for the minute. It owns the rounds and the minute.

Do not do a capability check. The skill ships in this plugin, so within one
release it is present with this skill or absent with it. Across releases, an
installed cache can be older than this file. Refer to the release discipline in
`docs/contributing/development-workflow.md`.

## Key Constraints

- **Delegate, never reimplement.** alignment and pushback contain the check logic. chain-review runs them. It does not duplicate their checks inline.
- **Read the actual chain.** Run `git zhi issue list --format json` and give real data to each lens. Do not summarize from memory.
- **Both lenses run every time.** If one lens produces findings, do not skip the other.
- **The user decides the next steps.** chain-review presents findings and options. It does not force a path.
