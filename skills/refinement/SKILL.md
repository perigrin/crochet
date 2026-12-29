---
name: refinement
description: Decompose a brainstorming spec into an executable git-zhi chain with milestone, issues, dependencies, and acceptance criteria
---

<!-- ABOUTME: Decomposes an accepted spec into a git-zhi chain of milestone, issues and criteria. -->
<!-- ABOUTME: Dispatches the architect, decomposer, SQE and technical writer prompts beside this file. -->

## Prerequisites

Before you continue, run `which git-zhi` to make sure that `git-zhi` is available. If it is not found, run `crochet:install` to set it up.

# crochet:refinement

This skill replaces `superpowers:writing-plans`. It changes a validated design spec into an executable git-zhi chain. In the pipeline, it is between brainstorming and chain-review.

## Trigger

Start when an approved design spec exists (the output of `superpowers:brainstorming`) and the user says "go", "plan this", or "break this down."

## Input

The input is a spec file path (e.g., `docs/plans/2026-03-15-parser-design.md`).

## Process

The agent roles execute in sequence. Each role reads the spec and the codebase. Then it creates or changes the chain state through `git zhi` CLI commands.

### Step 0: Preflight

Invoke `crochet:preflight` as the first action. It checks that git-zhi is available and reads the capabilities manifest. It returns the capabilities map, which later steps use for conditional dispatch.

### Step 0.5: Pipeline-Readiness Pre-Checks

Before decomposition starts, run these pipeline-readiness checks against the spec and the codebase:

1. **Source control conflicts** — run `git status` and `git diff --stat` to find source control problems. If there are uncommitted changes or merge conflicts, report them. Ask the user to resolve them before you continue. A dirty working tree can cause chain problems later.
2. **Omissions check** — scan the spec for referenced files, modules, or dependencies that do not exist in the codebase. List all omissions. Ask the user to confirm whether each one is intentional (new work) or unintentional (missing context).
3. **Scope check** — read the codebase structure and compare it with the spec. Flag each area where the spec seems to contradict the existing architecture or naming conventions. Do not block on these findings. Show them and continue, unless the user asks you to stop.
4. **Feasibility assessment** — check that the spec is feasible with the codebase maturity, the existing dependencies, and the available infrastructure. Flag each aspect that seems infeasible. Ask the user to confirm before you continue.

If all four checks pass, continue to Step 1. If you find problems, show them as a numbered list. Then ask the user: "Proceed anyway, or stop to address these first?"

### Step 1: Lazy Initialization

Do these steps before an agent runs:

1. Check that `CONTRIBUTING.md` exists. If it does not, run `git zhi docs --help` to probe for the docs companion. Do not test whether a file is on `$PATH`, because a stale symlink can exist and still not dispatch.
   - If the companion is available, run `git zhi docs init` to scaffold the canonical structure.
   - If it is not, create a minimal CONTRIBUTING.md. In it, name the tech stack and the commands that check it.
2. **Fit what the scaffold wrote before trusting it.** `docs init` writes a template. The template has contributing docs that describe git-zhi's own Go build. It also has six Short Links, and some of them point at directories that contain nothing.
   - Rewrite or remove the contributing docs.
   - Give each doc a non-empty `covers:`.
   - Remove the links whose directories contain no files. Git does not track empty directories, so those links are dead on the first clone.
3. **Commit before verifying** — run `git commit` on the scaffold. Then run `git zhi docs check`. The check reads the working tree. Thus a clean result over uncommitted files tells you nothing about what a collaborator will get.
4. Check that `CLAUDE.md` exists. If it does not, create one that imports the live layer. Do not only refer to the live layer.

### Step 1.5: Record Acceptance

The spec can be a decision under `docs/decisions/` whose frontmatter says `state: proposed`. If it is, set it to `state: accepted` now, before you dispatch the architect.

This step records an acceptance that already occurred. It does not make an acceptance. A decision is accepted when its assessment reaches a fixed point. A fixed point is a round in which no blocking finding is held or raised. This step is the durable record of that judgment.

The author can be in that assessment session. The rule requires at least one participant who was not the author and was not a role that holds no view. Do not ask for confirmation. The decision was made at the assessment, and a new question would re-litigate it here.

If no assessment exists, **invoke `crochet:assess` for a cursory one**. Do not refuse. Let assess write the file and name it. Do not write the file here. This step runs before Step 2 names the milestone, so the archive key does not exist yet. Assess settles that key.

People work around a gate that refuses. Then there is no gate and no record that someone skipped it.

Do not change any other `state:` value. A decision that is already `accepted` stays in that state. Do not refine a decision that is `declined` or `superseded`. Report that, and stop.

### Step 1.6: Carry the assessment and the criteria onto the milestone

Run this step after Step 2, because it needs the milestone that the architect creates. Do these steps:

1. **Rename the assessment to the milestone.** assess names it after the decision, because in the nominal position no milestone exists yet. Now a milestone exists. Rename `docs/assessments/<NNNN>.md` to `docs/assessments/<milestone>.md`.
2. **Copy the assessment into the milestone body.** Use `milestone add --body` at creation, or `milestone edit --body` after creation. Always copy the assessment, and do not move it. The archive file is the durable record. `refs/zhi/` is not pushed, so the milestone body is in only one clone.
3. **Carry the decision's acceptance criteria onto the milestone.** A milestone is the unit of delivery, and it had no criteria of its own. Criteria were on issues, which are units of work. The decision's criteria are the milestone's criteria, and `crochet:review` verifies them there.

Without step 3, the delivery has no criteria at its own boundary. Then nothing checks the decision's acceptance criteria when the decision is delivered.

### Step 2: Architect Agent

**System prompt:** `architect-prompt.md`

**Reads:**
- The spec file
- CONTRIBUTING.md (project conventions)
- The existing codebase structure (`find . -type f -name '*.go'` or equivalent)
- `git zhi milestone list --format json` (existing milestones)

**Produces:**
- Milestone name, due date, resolution command
- A milestone context block (Context, File Structure, Design Rationale). The architect attaches it to the milestone with `milestone add --body`. It also returns it to the orchestrator, so the decomposer can get issue context from it.
- Calls: `git zhi milestone add <name> --due <date> --resolution <cmd> --body -`

### Step 3: Decomposer Agent

**System prompt:** `decomposer-prompt.md`

**Reads:**
- The spec file
- The new milestone (`git zhi milestone show <name> --format json`)
- CONTRIBUTING.md

**Produces:**
- Issues with titles, dependencies (blocked_by), structured context (paths, commands, entrypoints), Steps (RED-GREEN-COMMIT choreography), and positive acceptance criteria
- One issue for each call: `git zhi issue add "<title>" --milestone <name> --body "<body>"` for a short body. For a long body, pipe it into `--body -`. Confirm that the body is stored. An exit code of 0 is not sufficient. See `crochet:how-to-use-git-zhi`.
- Dependencies wired at creation with `--after <ref>`/`--before <ref>` on `issue add`, or after creation via `git zhi issue edit <id> --block <other-id>`, where `<id>` blocks `<other-id>`

### Steps 4 and 5: Quality and Documentation (Parallel Dispatch)

After decomposition, two independent agents add to the issues. One agent adds negative scenarios. The other agent adds documentation steps. Neither agent depends on the output of the other, so they can run concurrently.

**If `superpowers:dispatching-parallel-agents` is available** (check preflight capabilities):
  Use `dispatching-parallel-agents` to dispatch the two agents in parallel. Give each agent its system prompt and the issue list. Collect the results from the two agents before you continue to Step 6.

**Otherwise:**
  Run Step 4 and then Step 5 in sequence: SQE first, then the technical writer.

#### Step 4: SQE Agent

**System prompt:** `sqe-prompt.md`

**Reads:**
- The positive acceptance criteria of each issue (`git zhi issue show <id> --format json`)
- The spec file (for domain context)
- Does NOT read implementation code

**Produces:**
- Negative scenarios for each issue: boundary conditions, error paths, race conditions, invalid inputs, state corruption
- Updated issues via `git zhi issue edit <id> --body -` (a full-body replace that reads from stdin). The revised body contains `### Negative Scenarios`.

#### Step 5: Technical Writer Agent

**System prompt:** `techwriter-prompt.md`

**Reads:**
- The spec file
- The existing docs (`git zhi docs health --format json` if available, else `ls docs/`)
- The context paths of each issue

**Produces:**
- Doc update steps added to code issues (e.g., "update docs/architecture/parser-design.md")
- Standalone documentation issues for new guides, ADRs, architecture overviews
- Issues created one at a time via `git zhi issue add "<title>" --milestone <name> --body "<body>"`, with dependencies wired after creation via `git zhi issue edit`

### Step 6: Report

Output this summary:
```
Created/updated:
  CONTRIBUTING.md
  CLAUDE.md
  docs/ (scaffolded)

Created:
  milestone <name>  (<description>)
  issue <id>  "<title>"  (no deps)
  issue <id>  "<title>"  (blocked by <id>)
  ...

Chain ready. N issues (M code, K docs), critical chain length: L
Max parallelism: W workers (at issue <id>)
Run: git zhi list
```

## Key Constraints

- Do all chain interaction through `git zhi` CLI commands. Never access `refs/zhi/` directly.
- The SQE agent never sees implementation code. It sees only specs and acceptance criteria.
- Run each agent role as a new subagent on `opus`, with its own system prompt. Name the model on the dispatch.
- Lazy init is idempotent. It is safe to run on repos that already have the docs structure.
