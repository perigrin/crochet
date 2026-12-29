---
name: execute
description: Drive the full SDLC execution loop — pick issues from the DAG, run TDD with review gates, close issues, complete the milestone
---

<!-- ABOUTME: Drives the execution loop: assigns picks to workers, runs TDD per issue, and gates each issue. -->
<!-- ABOUTME: Covers worker identity, the selection protocol, review tiers and milestone completion. -->

## Prerequisites

Invoke `crochet:preflight` as the first action. This plugin contains it, so it
is always present. It is not one of the optional integrations below. It checks
that git-zhi is available. It returns the capabilities map that every
conditional reference in this skill uses.

# crochet:execute

This skill replaces `superpowers:executing-plans` for git-zhi workflows. It
drives execution from the chain, not from a markdown plan file.

## Trigger

Use this skill when a chain exists (the output of `crochet:refinement`) and the
user says "execute", "build this", or "start working."

## Input

The input is a milestone name (e.g., `v0.3.4`). If the user gives no milestone
name, use `git zhi milestone list --format json`
to find the active milestone (state neither `completed` nor `stopped`).

`--step` is the only flag. It asks for confirmation before each issue.
Without it, execution runs straight through. See Loop control in Step 2.

## Process

### Step 1: Load Chain State

```bash
git zhi milestone show <milestone> --format json
git zhi list --milestone <milestone> --format json
```

Count the open issues. If there are zero, go to Step 5 (completion).

### Step 2: Pick Next Issue

#### Loop control — decide this here, every time

The loop re-enters here, so the rule is here and not in Key Constraints. Key
Constraints is too far away for you to read it at the moment the rule applies.

**Continuing is the default.** Pick the next ready issue and continue in the
same turn. Only `--step` changes this. With it, confirm before each issue.

Running through is the default because the pause never made this safe. The
gates are the acceptance criteria, the dependency graph and the review at Step
4. A human who approves each issue in turn does not do a review. To ask again
re-litigates a decision that the user already made. The invocation of this
skill was the go-ahead, as a request for refinement is what accepts a proposal.

**Ending your turn is a pause.** A progress report, a summary of a finding or a
narration of what occurred all end the turn. The default forbids exactly that.
To stop and ask a question is the same as to stop and talk. In both cases, the
user must prompt you again.

The urge to report is not a reason to stop. The chain already shows progress:
`git zhi list --milestone <name>` and `git zhi milestone show <name>` show it
without you in the loop. Keep anything worth saying until the end.

**Escalating is also pausing, and it will not feel like it.** The other way to
break this rule is not narration. It is a judgment call that seems to belong to
the user: a design choice, a naming decision, or a question about intent. From
the inside, that feels like escalation and not like a stop. Thus a rule about
pauses does not seem to apply, and you can quote this paragraph while you break
it.

The test is not how important the question feels. The test is: **can I settle
this myself?** Usually the answer is yes. Usually that is also faster than the
paragraph that explains why you could not. Measure it. Read the code. Run the
command. Escalate when the answer is really not in the repository: a preference
that only the user holds, or an action that the user did not authorise.

**Default does not mean never stop.** It means no routine pause between
issues. Stop when one of these conditions is true:

- No worker is live and the pool is empty. This is the end of the run, under
  "After every return" below.
- A stand-down left its issue pending or reopened, and no worker is live. This
  is the held-slot rule in the same section.
- A permission was denied, or a refusal occurred that the protocol does not
  handle. The protocol handles two refusals as stand-downs, under "After every
  return" below. One is a `next` that does not return the dispatched issue
  (including its exit 1 on `no actionable issues`). The other is a refused
  `start`. A failed read is not a stop: retry it up to its bound first.
- An acceptance criterion fails and you cannot make it pass.
- A decision really belongs to the user: a deletion that the user did not
  approve, or work that belongs to another repo or another session.

An empty ready set is not on that list. While a worker is still live, its close
can unblock more of the milestone. Thus the run waits for that worker and does
not end.

Then report one time, and include everything. The one end-of-run report names
each milestone issue that is not done, and why:

- each issue still in the pool, with git-zhi's refusal text for an issue whose
  start was refused;
- each issue still blocked by an unfinished issue, with the issue that blocks
  it;
- each issue whose ownership a worker reported as unknown;
- each issue whose give-back read failed past its bound, with its assignment
  left as it was;
- each lost start left in progress under another actor.

This report does not include the issues that the run itself still holds at a
normal end. Those belong to perigrin/crochet#27.

No check enforces this rule. It is a rule about what an agent chose to do, and
nothing in the repository recovers that afterwards. Thus the rule is where the
agent makes the decision. That is the honest ceiling for a rule of this kind.


#### Worker identity — once per run, before any dispatch

Every agent in one repository inherits the same git author config. Without
this step, all the agents resolve to the same actor. Each agent then "resumes"
what another agent started, and mutual exclusion excludes nothing. Mint an
opaque id for this run: `<run-id>`, a few random characters. Set the worker's
token as a prefix on **each `git zhi` command** that the worker runs:

```bash
ZHI_ACTOR=agent:<run-id>-<n> git zhi next
```

Do not use an `export`. An agent harness runs each shell command as a separate
process, so an export does not survive to the next command. The worker then
falls back to the git author. That is the collapse above, for exactly that
worker.

The same token on each command is still one declaration of identity. The read
side and the write side resolve the same actor, and nothing passes a different
actor by flag. Give the token to the worker at each pick, not at worktree
creation. A worktree is only preferred below, and a worker that takes either
fallback has no worktree step.

**Every pick gets a fresh `<n>`**, on the parallel path and on the one-worker
path, so a token names exactly one issue. Do not reuse a token, because `next`
resumes a reused token's earlier issue when it is reopened, and returns that
issue instead of the new pick. This is still one identity per worker per issue, the same on the
read side and the write side. A reopen in Step 4 keeps the issue's own token,
so the worker that holds the reopened issue can still reach it.

Do not derive `<run-id>` from the milestone name. Milestones share prefixes
(`rfc-0001` and `rfc-0001-followups`). The reclamation rule below would then
match across them and clear the assignments of another run.

Then reclaim what a dead run left:

- **Clear each assignment that has an `agent:` token that is not a token of
  this run.** A token is not this run's when it does not have this run's
  `agent:<run-id>-` prefix. The test is the prefix, not one exact token,
  because a run holds one token per pick, not one token in total. An issue that
  is still assigned to a worker that no longer exists is outside the pool,
  because the rule below assigns only unassigned issues. Never touch a `human:`
  value, or an `agent:` name that is not a run token.
- **Assign only issues that are currently unassigned.** Never dispatch for an
  issue that is assigned outside the workers of this run. Thus, when you assign
  an issue to yourself, you remove it from the orchestrator's pool, as a reader
  expects.

Assignment is a hint, not a lock. It attracts its own worker and repels nobody.
Ownership is the actor on the in-progress transition.

#### The pick — before every dispatch, on both paths

Workers do not choose their issue. The agent that orchestrates chooses, by
assignment. Before a worker calls `next`, the orchestrator takes one issue from
the milestone's ready set. It assigns that issue to the token that the worker
will use:

```bash
git zhi issue list --ready --milestone <milestone> --format json
git zhi list --critical --format json
git zhi issue edit <id> --assign agent:<run-id>-<n>
```

These commands are the orchestrator's, so they carry no `ZHI_ACTOR`. The
worker's token goes only on the commands that the worker runs. The give-back
below is also the orchestrator's.

On 0.8.0, `--assign` overwrites the assignment that the issue holds, and it
overwrites a human's assignment too. The pool read and the assign are two
commands, so an assignment made between them is overwritten. Read the pool
immediately before you assign, to make that window smaller. Nothing here
closes the window.

**Self-resume comes before any pick.** An agent told to continue mid-issue
first resumes the issue that it already holds, under that issue's own token. It
does this before it picks a new issue. When `next` under that token returns its
own in-progress issue, run no transition. `start` is refused on an issue
already in progress, and `--state resume` is refused while its session is open.
Skip the stand-down and the ownership check after start, and go directly back
to Step 3.

The one exception is a paused issue. A paused issue takes `--state resume`
before Step 3, because its session is closed. The `state` of a paused issue
stays `in-progress`. Only `sessions[-1].ended_at` in
`git zhi issue show <id> --format json` marks the pause. Thus run
`--state resume` only when the last session has an end time. A prior run's
in-progress issue is not self-resume. Its token belongs to no live worker, so
it is the dead-worker case, and this skill's selection does not apply to it.

**The pool.** Get the ready rule from the query. Never compute it by hand. Keep
only issues with no assignment. When nothing is assigned, the ready JSON leaves
out the `assigned` field and does not set it to null. Thus a missing `assigned`
field means unassigned.

Any value at all, a `human:` value too, removes the issue from the pool. Thus
the pick never takes an issue that a human assigned. Query with
`issue list --ready`, not bare `list --ready`. The bare form returns only each
issue's `id` and `title` under `ready_set`. The filter then has nothing to read
and would dispatch human-assigned issues.

**The order.** Issues on the `critical_chain` key of `list --critical` come
first, in the order of that key. Do not use the `issues` key, which is every
issue in creation order. The other issues follow by `created` ascending, and
the UUID breaks equal values. Thus two passes over the same pool always give
the same order. `critical_chain` can be null, or absent from the JSON when no
chain is open. Then every ready unassigned issue falls through to creation
order.

Read the critical chain again at every pick, and never cache it from the first
pick, because the chain moves as issues close. No other order applies, so
`urgency` has no effect.

This has a recorded cost. `list --critical` reports the one repo-wide chain
and ignores `--milestone`. When another milestone holds the chain, none of the
chain's issues is in the pool, and a milestone-scoped critical order is lost.
Bare `next` never gave one either. The cost goes away if git-zhi ships a
milestone-scoped `next`. That is noted in perigrin/git-zhi#35, and it was not
shipped when that issue closed in 0.8.0. The JSON shapes above were
observed on 0.7.2.

**Who mints `<n>`.** On the parallel path, the orchestrator mints a fresh `<n>`
at each pick. It gives that token to the worker that it dispatches for the
issue. On the one-worker path, the agent is both orchestrator and worker. It
mints the `<n>` itself, at the pick that Step 4's return to this step
re-enters. It does not mint it in the once-per-run identity block above.

`--step` uses this same pick. Ask its confirmation about the issue that the
pick chose, after the pick. The confirmation is never a separate selection.

**If `superpowers:dispatching-parallel-agents` is available** (check preflight capabilities):
  Run the pick before each dispatch. Dispatch one agent per picked issue, each
  with the token that its pick assigned. Give the worker's model explicitly,
  from the issue's `model:` label. `model:sonnet` dispatches on `sonnet`, and
  `model:opus` or no label dispatches on `opus`. If you do not set the model,
  the worker inherits this session's model and the label decides nothing.
  Dispatch no more workers than there are unassigned ready issues in the pool,
  and stay within `wip_limit`.

  Read the cap with `git zhi config --format json`:

  - **`wip_limit` above zero** — dispatch no more workers than it permits.
  - **`wip_limit` of zero means *no limit*, not *no workers***. It is the
    default in a repo that did not set one, so this is the usual case.
    Dispatch as many workers as the work and the machine can take.

  `wip_limit` caps the issues in progress across the chain. Independently,
  git-zhi enforces a per-worker WIP of one. Together, the two make a
  parallelism throttle, and nothing more is necessary. Follow the
  dispatching-parallel-agents skill for agent coordination and result
  collection.

  **Give each parallel agent its own git worktree.** Parallel agents that
  commit to the same repo and branch race on git's shared staging index. This
  occurs even when their file scopes are fully disjoint. One agent's
  `git add`/`commit` can sweep another agent's staged files into the wrong
  commit. This forces soft-resets and serializes the work that parallelism was meant to
  overlap.

  This directly conflicts with the "each agent commits its own changes, never
  squash" discipline (Step 3). To get true concurrency, isolate each agent:

  - **Preferred:** run each agent in its own git worktree (e.g. the Agent
    tool's `isolation: "worktree"`), so that each agent has a private index.
    Collect and integrate the branches after the agents finish.
  - **Or partition by repo** — if the ready issues touch different
    repositories, dispatch at most one agent per repo, so that no two agents
    share an index.
  - **If agents must share a branch** (no isolation available): tell each agent
    to stage only its own paths (`git add -- <exact files>`, never `git add -A`
    or `git add .`). Tell it to examine `git status` again immediately before it
    commits. Tell it to expect a soft-reset and a re-stage if another agent's
    files were swept in.

  Disjoint file scope is necessary but NOT sufficient for concurrent commits.
  Index isolation is what makes parallel execution really parallel.

**Otherwise:** one worker, which is its own orchestrator. It runs on this
session's model, whatever the issue's `model:` label says, because nothing is
dispatched for it. It runs the pick. It works the picked issue with that pick's
token set on each `git zhi` command. It comes back to the pick when Step 4
returns here.

#### The hand-over — what each worker does with its pick

The orchestrator dispatches a worker for one issue. It gives the worker the
full id of that issue and its token. The worker does not choose. The pick above
already chose, by assignment, and `next` hands the assigned issue over:

```bash
ZHI_ACTOR=agent:<run-id>-<n> git zhi next --format json
```

Use it bare, with **no actor flag**. The token is set on the command, as on
every `git zhi` command that the worker runs. The identity is already in the
environment. If you give it on the read side while the write side reads the
environment, you cause the split-identity failure that this rule prevents.

On 0.8.0, `next` returns the asking worker's own assignment before any other
ready issue. When nothing is assigned to the worker, it returns some other
ready issue, even one assigned to someone else. That is why `next` confirms
the pick and does not make it.

**The worker starts nothing unless `next` returns exactly that id.** "Assigned
to my token" is not the test. The earlier reopened issue of a reused token also
passes that test, and `next` returns that issue first. If the output is not
that exact id, the worker starts nothing, stands down and returns to the
orchestrator. Such output includes another issue,
`no actionable issues for actor <id>`, the plainer `no actionable issues`, or
`no issues found`. 0.8.0 prints the last one when the chain is empty.

Read the id from the JSON `id` field. Never read it from the text output. The
text output prints an 8-character short id. Below 0.8.0, short ids collided for
issues created together (perigrin/git-zhi#37). 0.8.0 prints the uuid's random
tail, which differs, but it is still a label and not the id.

Start the issue by its literal id:

```bash
ZHI_ACTOR=agent:<run-id>-<n> git zhi issue edit <id> --state start
```

Never start it by an empty or unset variable. On 0.8.0, git-zhi refuses an
explicitly empty ref with `empty issue ref`. But an unset variable that removes
the argument leaves no ref, and no ref means HEAD, the repository's current
issue.

**The ownership check, after every `--state start`.** This includes Step 4's
restart after a reopen. The start records a transition under `ZHI_ACTOR`, and
the check reads it back:

1. Wait at least the settle interval, five seconds. Then read the issue again:

   ```bash
   ZHI_ACTOR=agent:<run-id>-<n> git zhi issue show <id> --format json
   ```

   The wait is the point. A concurrent start that lost hides in the moment
   right after the start, and a read with no settle time looks straight
   through it. Thus the wait is a requirement, not a particular command:

   - Wait at least the settle interval before every re-read, retries included.
   - Use the harness's own waiting mechanism where it has one. In Claude Code,
     that is the Monitor tool with an until-loop. Otherwise, use `sleep 5`
     where the shell permits it.
   - Never re-read before the wait is complete. Issue no other command until
     the wait returns.

   A harness that blocks a foreground `sleep` applies a safeguard. Meet it with
   the mechanism that it offers, not with a command chosen only because it is
   not called `sleep`. Do not put the wait in the background either. A
   background wait returns immediately, and the read runs a fraction of a
   second later.

2. The worker owns the issue when its `state` is `in-progress` **and** the
   latest transition's actor is its own token. The latest transition is the
   last entry of `transitions`, and each entry has `state`, `actor` and
   `timestamp`. Both conditions are necessary. A start refused after Step 4's
   reopen, for example for `wip_limit`, leaves the issue `reopened` with the
   worker as its latest transition's actor. Thus the actor alone would pass a
   start that did not occur.

3. If a read fails, or returns something that is not the issue, retry it. A
   failed read never counts as won or lost, because it says nothing about who
   holds the issue. Each retry repeats the same wait and read, so every read
   gets the same settle. The limit is three reads. When the worker reaches the
   limit, it stops and returns to the orchestrator. It reports that the
   ownership of `<id>` is unknown.

   This is not a stand-down, and the stand-down's unassign does not run on it,
   because the worker can hold the issue. The worker reports the issue by name,
   for a person to settle.

**A stand-down** is what a worker does when it does not own the issue that it
was dispatched for. This occurs when `next` returned something else, when the
start was refused, or when the check found another state or another actor. The
worker runs no further transition on the issue and returns to the
orchestrator. It says which of those occurred. It quotes git-zhi's refusal text
when there was one. That text offers `--force`; never use it. On 0.8.0 it
overrides `wip_limit`, and the refusal is the protocol working, not an
obstacle to it. "After every return" below tells what the orchestrator does
next.

From 0.8.0, git-zhi refuses the second of two concurrent starts on one issue,
with `changed by another process since it was read` or `cannot start: issue is
in-progress` (perigrin/git-zhi#35). Below 0.8.0, both starts could be recorded.
The check stays, because a start that git-zhi accepts can still belong to the
claim of someone else. The check makes a worker that sees another actor's
transition back off, and not work an issue that someone else holds. Within one
run, the pick already keeps two workers off one issue. Thus what gets to the
check is a start refused for `wip_limit`, or an actor outside the run that
takes the issue.

#### After every return — give back, wait, or re-dispatch

A worker is **live** from its dispatch until it returns to the orchestrator.
Only its final report is a return. A worker that waits on its own background
work has not returned. A Monitor wait ends a dispatched agent's turn, and the
agent resumes when the wait completes. Thus a harness notice that a worker
waits on its own work leaves it live. Every return comes here, with one worker
or many, and you handle it in this order.

**A stand-down gives its assignment back, if the assignment is still the
worker's.** Read the issue first:

```bash
git zhi issue show <id> --format json
```

If its `state` is `in-progress` under another actor (the latest transition's
actor is not the worker's token), the start was lost. Leave the issue alone. It
stays in progress under the other actor. Do not unassign it, and do not
re-dispatch it from here. That case belongs to perigrin/crochet#27.

If the read itself fails, retry it under the ownership check's bound. When the
retries are exhausted, leave the assignment as it is, because an unassign
without a read could clear the assignment of someone else. Name the issue in
the end-of-run report. When the read succeeds, run
`git zhi issue edit <id> --unassign` only if its `assigned` field still has
that worker's token. Never touch an assignment that anyone set since, a human's
assignment too.

The guard is the orchestrator's own read, because on 0.8.0
`--unassign` clears any assignment, whoever set it, and it exits 0 even when
there is no assignment. The read and the unassign are two commands. Thus this makes
smaller the window in which someone else's assignment could be cleared, but it
does not close the window. When the issue is unassigned, it is back in the pool
that the pick uses.

**A held slot pauses dispatch until a live worker returns.** When a stand-down
leaves its issue not in progress (pending or reopened), dispatch no other
worker until a live worker returns. A start refused for `wip_limit` is one way
that this occurs. A `next` that returned the wrong issue is another way. This
rule takes precedence over re-dispatch for that return.

Without this rule, a slot held from outside the run turns give-back and
re-dispatch into a loop. On 0.8.0, with `wip_limit` 1 and an outside actor that
holds the slot, git-zhi refuses every start with
`WIP limit reached: 1 issue(s) already in progress (limit 1)`. The issue stays
`pending`, and it is back in `issue list --ready` when it is unassigned. A slot
that becomes free inside the run lets re-dispatch continue when that worker
returns.

- **If no worker is live, the run ends.** Its report names every issue still in
  the pool, with git-zhi's refusal text for the refused issue.
- **On the one-worker path, the agent that runs the loop does not count as
  live**, because it would wait on itself. Thus a refusal there ends the run.

**Otherwise, re-dispatch.** On every other return (an issue finished, or a
stand-down that left nothing waiting), run the pick again for every slot that
the caps above leave free. Dispatch a worker for each slot, so that a close
that unblocks several issues makes the run wide again. On the one-worker path,
this is Step 4's return to the pick. The run ends when no worker is live and
the pool is empty, not when the ready set is empty. A live worker's close can
unblock more issues.

### Step 3: Inner Loop (Execute Issue)

The inner loop drives TDD iteration for each issue. When a Ralph Loop is
available, the inner loop uses it for automated iteration with completion
detection.

Read the full context of the issue:
```bash
ZHI_ACTOR=agent:<run-id>-<n> git zhi issue show <id> --format json
```

Extract these from the issue:
- The title and acceptance criteria (positive and negative scenarios)
- The context paths (files to read)
- The steps (implementation choreography, if present)
- The review findings from prior PAAD passes (if the issue was reopened)

**If `superpowers:test-driven-development` is available** (check preflight capabilities):
  Follow the `superpowers:test-driven-development` skill for the implementation cycle.
  Write a failing test first. Then implement until it passes (red-green-refactor).
  Give the issue's acceptance criteria as the definition of done.
  After the tests pass, run: `/simplify` (code-simplifier on changed files).
  If the simplifier finds issues, fix them and run the tests again.
  Commit frequently with descriptive messages.

**Otherwise:**
  Follow TDD manually. Write a failing test for the next AC item.
  Implement until it passes. Then refactor.
  Do this again for each acceptance criterion.
  After the tests pass, run: `/simplify` (code-simplifier on changed files).
  If the simplifier finds issues, fix them and run the tests again.
  Commit frequently with descriptive messages.

**Max iterations safety valve:** If the issue did not converge after 10 passes:

**If `superpowers:systematic-debugging` is available** (check preflight capabilities):
  Invoke `superpowers:systematic-debugging` to find why the issue is stuck,
  before you continue.

**Otherwise:**
  Stop and report the blocker. Think about a split of the issue or a
  clarification of the AC before you try again.

**Known issue: completion detection may fail** on long conversations where
the JSONL transcript contains unescaped control characters (see
[claude-plugins-official#760](https://github.com/anthropics/claude-plugins-official/issues/760)).
If execution does not stop although the work is done, cancel it manually. Then
verify completion with these checks:
- `git log` for commits that cover all AC
- `go test ./...` (or equivalent) for green tests
- The issue state. If the work is done, go to Step 3.5.

**Commit strategy:** Commit frequently with descriptive messages. Each
iteration should leave committed state, so that the next iteration can build on it. Do
not squash or amend. The commit history is the iteration history.

### Step 3.5: Sanbao Gate Analysis

After execution is complete, close the issue. Then compute a sanbao snapshot to
find the review tier.

```bash
ZHI_ACTOR=agent:<run-id>-<n> git zhi issue edit <id> --state done
ZHI_ACTOR=agent:<run-id>-<n> git zhi sanbao <milestone> --format json
```

Sanbao operates at milestone scope. Extract the target issue's metrics from
the per-issue `difficulties[]` array and from the `complexity` domain in the
JSON output.

**Choose the review tier yourself from those numbers.** The tier is Tier 1
(`paad:alignment` only) when all of these are true:

- the difficulty score is below 0.4;
- there are at most 2 hotspot files;
- MPG is at most 3. MPG is the issue's commit count, the sum of `commits` over its `sessions[]`. Sanbao's per-issue entry does not carry it, so read it with `git zhi issue show <id> --format json | jq '[.sessions[]?.commits] | add // 0'`;
- no change coupling is unexpected for this issue's scope.

Otherwise, the tier is Tier 2 (the full PAAD suite). The thresholds are
arithmetic. Only the decision whether a coupling pair is unexpected needs a
judgment, and you have the issue's context to make it. Record the tier and the
numbers that caused it in the gate log.

### Step 4: Issue Gate (PAAD Review)

Run PAAD for the tier that you chose in Step 3.5.

**Run the checks on a runner first.** Dispatch a fresh subagent on `haiku` to
run the issue's acceptance-criteria commands and the project's test command.
The runner writes the raw output of each command to a separate file. The files
are outside the repository, so no commit can sweep them in. For each command,
the runner returns the command, its exit status and the file's path. It gives
no verdict.

The runner's final text is cut at about 4,900 characters, and a truncated log
read as complete gives a wrong verdict. To run a command and copy its output
needs no judgment, and a cheap model can misread why something failed. Give the
paths to the reviewer below. The reviewer reads the raw output files wherever
the cause of a failure is important. It never takes the runner's summary as a
finding.

**Dispatch the lenses to a fresh subagent on `opus`. Do not run them yourself.**
You wrote the commits that they judge. The composition rule in
`docs/decisions/0003-acceptance-by-refinement.md` applies to this gate as much
as to assessment. A reviewer that is the executing agent is the failure that
the gate must catch.

**A lens that cannot run in-session reports inline, and that is the expected
shape.** `paad:agentic-architecture` and `paad:agentic-review` both refuse a
session that already has substantive history. An execution session always has
that history when it gets to Step 4. Both lenses also want to write reports
into `paad/`. Apply their taxonomies and evidence discipline to the scoped
subject, and report in the message. Say which lenses ran fully and which you
applied inline, so that the record does not claim a dispatch that did not occur.

**Tier 1:**
1. **paad:alignment** — check implementation against the issue's AC

**Tier 2:**
1. **paad:alignment** — check implementation against the issue's AC
2. **paad:agentic-architecture** — check structural choices
3. **paad:agentic-review** — check for debt, security, coverage gaps

Tier 2 is expensive. The two multi-agent lenses dispatch approximately a dozen
subagents between them. That cost is why agents skip this gate, and agents work
around a gate that is too expensive to run. Thus, if you decline it, decline it
in writing and not silently.

**Evaluate findings:**

- **In-scope findings** (directly related to this issue's AC) AND reopens < 3:
  add the findings to the issue body as a `### Review Findings` section. Reopen
  the issue with a two-step state transition. Then go back to Step 3 for
  another execution pass.
  ```bash
  # Append findings to issue body via --body on stdin. The dash is the stdin
  # argument: `--body` is a string flag, so a bare one consumes nothing and the
  # binary rejects the command while the transitions below still succeed.
  echo "<current body>

  ### Review Findings

  <findings>" | ZHI_ACTOR=agent:<run-id>-<n> git zhi issue edit <id> --body -
  ZHI_ACTOR=agent:<run-id>-<n> git zhi issue edit <id> --state reopen
  ZHI_ACTOR=agent:<run-id>-<n> git zhi issue edit <id> --state start
  ```
  The next execution pass reads the issue and sees the findings. The reopen
  and the restart run under the issue's own token, not a fresh one. Thus `next`
  still hands the reopened issue to its worker. The restart goes through the
  ownership check in Step 2, as any other start does.

- **In-scope findings AND reopens >= 3:** Stop and report: "Issue <id> exceeded
  max review passes (3). Consider splitting the issue or revising the AC."

- **Out-of-scope findings** (new work beyond this issue): create new issues in
  the same milestone.
  ```bash
  git zhi issue add "<finding title>" --milestone <milestone>
  ```

**Record the tier and the outcome, including on a clean pass**, as a checklist
entry in the milestone body. Record which tier you chose in Step 3.5 and why, which
lenses ran, and whether the gate was backfilled. Then go back to Step 2. Its
"After every return" section re-enters the pick, where the orchestrator assigns
the next issue and `next` hands it over. Its Loop control section decides
whether that occurs now or after confirmation.

**Write it on a clean pass especially.** Without the entry, an issue that
passed review and an issue where review never ran are byte-identical in the
chain. They have the same state, the same transitions, and no derived signal
for "reviewed". The gate then becomes unfalsifiable from outside, and only a
person who reads this file can see a skip. This is not hypothetical: thirteen
issues in `rfc-0003` were closed that way, and `docs/assessments/rfc-0003.md`
records it.

**Between Step 3.5 and this entry, an issue is closed but not yet reviewed.**
That window is real, and `git zhi list` cannot show it. Thus the entry is what
makes done different from done-and-reviewed.

### Step 5: Milestone Completion

When all issues are closed, the order is important: verify, review, then write
the postmortem, then complete. If you complete first, the postmortem is gated
behind the thing that it must explain. Also, completion of the milestone runs
the verify gate over every done issue's acceptance criteria **and over the
milestone body's own**. Both are in scope at completion, which is why a
criterion in the milestone body is worth writing.

**Record a checklist entry in the milestone body** with **when execute was
satisfied, by whom, and whether it was backfilled**. Execute's derived signal is
the `Implements:` trailer on its commits, which shows that execute ran. Thus,
when the milestone implements a numbered decision, give each commit the
trailer `Implements: NNNN` in its final trailer block. It
cannot show that execute backfilled and did not run in place, and the entry is
for that. Where the entry and the trailer disagree, the disagreement is itself
a finding.

**Then run `crochet:review`** over the delivery before the postmortem. Nothing
else examines the milestone's diff as a whole. The per-issue PAAD passes above
review units of work, not the unit of delivery.

**If `superpowers:verification-before-completion` is available** (check preflight capabilities):
  Invoke it now, before you mark anything complete.

**Otherwise:**
  Run the project's own checks manually. Make sure that they pass before you
  continue.

Then run the postmortem. It writes to `docs/postmortems/` whether or not the
installed binary can attach it to the milestone:

```
/postmortem <milestone>
```

Then complete the milestone:

```bash
git zhi milestone edit <milestone> --state complete
```

If this repository builds an artefact, build and install it here, so that later
milestones run against current code. Crochet does not build one: it is
markdown, and its checks are `t/` and `xt/`.

### Step 6: Report

Output this summary:
```
Milestone <name> complete.

Issues executed: N
  <id> "<title>" — closed (M iterations, tier T, K review passes)
  ...

Gate analysis:
  Tier 1 issues: A
  Tier 2 escalations: B
  Avg difficulty score: X.XX

PAAD findings:
  In-scope reopens: K
  Out-of-scope issues created: J

Postmortem: see output above
```

## Key Constraints

- Do all chain interaction through the `git zhi` CLI. Never access refs
  directly.
- The orchestrator assigns each issue before dispatch. The worker's bare
  `git zhi next` hands it over, with identity set as `ZHI_ACTOR` on each command.
- A reopen needs two state transitions: `--state reopen`, then `--state start`.
- Sanbao's measured complexity, not heuristics, decides the review depth.
- Sanbao runs at milestone scope. Step 3.5 reads the single issue's metrics
  from it.
- PAAD is the outer gate. It decides whether an issue is really done.
- code-simplifier is the inner gate. It keeps each commit clean.
- An issue gets a maximum of 3 PAAD-reopen cycles. This prevents infinite
  cycles.
- The skill is idempotent. When you invoke it again on a partially executed
  milestone, it resumes from the current chain state and skips issues that are
  already closed.
- Execution runs through by default, and `--step` confirms before each issue.
  Step 2 states the rule at the loop boundary. This list does not repeat it, so
  there is one place to read it.
- Commit frequently, and never squash. The iteration history is valuable.

## Integration

- **crochet:preflight** runs first. It gives the capabilities map for all conditionals.
- **crochet:refinement** creates the chain that this skill executes.
- **crochet:postmortem** runs at milestone completion.
- **superpowers:test-driven-development** drives the implementation cycle (if available).
- **superpowers:systematic-debugging** handles stuck issues (if available).
- **superpowers:dispatching-parallel-agents** enables parallel issue execution (if available).
- **superpowers:verification-before-completion** gates milestone completion (if available).
- **sanbao** gives the per-issue complexity metrics for gate analysis.
- **paad:alignment** always runs at the issue gate (tier 1).
- **paad:agentic-architecture, paad:agentic-review** are the escalation at the issue gate (tier 2).
- **`/simplify`** (the built-in code simplifier of Claude Code) is the inner gate.
