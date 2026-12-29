---
name: pushback
description: Plan quality validation for issue chains. Before chain-review completes, it finds sizing problems, missing QA tasks, dependency cycles, critical chain issues, untestable acceptance criteria, and ACs whose commands git zhi verify cannot execute
user-invocable: false
---

<!-- ABOUTME: Plan-quality lens for crochet:chain-review: sizing, dependencies and criterion executability. -->
<!-- ABOUTME: Internal skill; checks that each criterion is a command git zhi verify can run. -->

## Prerequisites

Before you continue, run `which git-zhi` to make sure that `git-zhi` is available. If it is not found, run `crochet:install` to install it.

# crochet:pushback

This is an internal skill. crochet:chain-review calls it. It does a critical review of an issue chain plan for quality problems, before chain-review completes its analysis.

## Trigger

Only `crochet:chain-review` invokes this skill. It is not for direct invocation by users.

## Plan Quality Lens

Apply all nine checks to the issue chain. Every claim must cite specific issue IDs, milestone names, or dependency references from the chain.

### 1. Issue Sizing

Each issue should represent a single chunk of work. Flag issues that appear to contain multiple independent deliverables. Also flag issues so small that they should be merged with a sibling.

- Look for issues with five or more unrelated acceptance criteria.
- Look for issues whose title contains "and" to link two different concerns.
- Look for groups of issues that each touch a single file or function. Suggest a merge.

### 2. QA Tasks Present

Every code issue should have at least one negative scenario in its acceptance criteria. Flag issues that describe only happy-path behavior.

- "Creates a record successfully" without a corresponding "returns an error when the record already exists" is incomplete.
- Infrastructure and documentation issues are exempt from this check.

### 3. Dependency Sanity

Check dependency sanity. The relationships between issues must form a DAG (no cycles). No single issue should block an unreasonable number of downstream issues.

- Trace all `blocks` / `blocked-by` references and check for cycles.
- Flag any issue that blocks more than four downstream issues. This is a bottleneck, and it possibly needs decomposition.
- Flag dependency edges where the blocker and the dependent appear unrelated by file path or feature area.

### 4. Critical Chain Analysis

Identify the longest dependency chain (the critical chain). Flag excessive length, and record opportunities for parallelism.

- A critical chain longer than six issues for a single milestone is a warning sign.
- Identify issues with no blockers and no dependents. These can be worked in parallel. Record them.
- Flag issues on the critical chain that have low-confidence estimates, because they dominate delivery risk.

### 5. AC testability

Acceptance criteria must be concrete enough to write a test against. Vague criteria become invisible bugs.

- Flag criteria that use unmeasurable language: "works correctly", "is fast", "looks good", "handles edge cases".
- Each criterion should specify an observable outcome: a return value, an exit code, a rendered element, a logged message.
- Flag criteria with no observable output at all.

### 6. AC command executability

Testability (check 5) is about whether an AC is *conceptually* checkable. This check is about whether `git zhi verify` can *actually execute* the command. The reason is that `milestone edit --state complete` runs the verify gate. An AC whose command is not runnable blocks completion with a false "regression".

`git zhi verify` extracts and runs exactly the command inside the LAST paren-wrapped backtick span: `` - [ ] <desc> (`<command>`) ``. It does this on each checkbox line under `## Acceptance Criteria` (and its `### Positive Scenarios` / `### Negative Scenarios` subsections). **Parenthesization is the only marker.** The extractor treats a bare backtick span with no surrounding parens (`` `code fragment` ``) as prose and ignores it. It runs a paren-wrapped span verbatim via `sh -c`.

Because the extractor takes the last span, a criterion can mention parenthesised code in its description and still be verified by the command at the end. Before git-zhi 0.7.0, the extractor took the first span, so such a criterion ran its own description.

To see what the gate WOULD run, without execution, run the gate's own extractor:

```bash
git-zhi verify <milestone> --dry-run
```

Flag these problems, per issue:

- **No extractable command.** The issue has zero paren-wrapped AC commands. It cannot be verified, and `--state complete` will mark it unverifiable.
- **Non-runnable paren-wrapped span.** A `(`...`)` command is not a real shell command line. It is an un-substituted placeholder (`` (`t/<name>.t`) ``, `` (`<verification command>`) ``), a bare word (`` (`gate`) ``), or a language/code fragment (`` (`if ($c) {...}`) ``, `` (`sub foo { }`) ``). These fail as invalid shell and become false "regressions".
- **Code fragment wrongly paren-wrapped.** A Negative Scenario has its *subject* code written as `` (`<perl fragment>`) `` instead of in bare backticks. The subject is a description, not a command. Only the verification command of the SCENARIO goes in parens. Put the fragment in bare backticks, and paren-wrap only the runnable check.
- **Multiple commands on one line.** `git zhi verify` runs only the LAST paren-wrapped span per checkbox and silently drops the others. Flag AC lines with two or more `(`...`)` spans. Split them across lines.

The fix for a flagged AC is to paren-wrap exactly one runnable shell command, for example a `prove`/`perl`/`go test`/`git` invocation with real paths, runnable from the repo root. The fix also demotes every code fragment or placeholder to a bare backtick, which the extractor ignores.

**From git-zhi 0.7.0, `verify --dry-run` extracts regardless of issue state.** So on a fresh chain, it reports the criteria that this lens exists to check. Below that floor, it read only *done* issues and returned nothing on the chain that this lens always runs against. The check then passed because it produced no output. That is the failure the check exists to catch, in the shape of a pass.

`crochet:preflight` reports the installed version against the floor but does not block on it. So confirm the version before you trust the dry run. In all cases, compare the count of criterion lines with the spans found. A line that yields no span is the "no extractable command" case. If you count only the spans that you extracted, you cannot see that case.

### 7. Run every criterion against the tree

**A criterion is not reviewed until you run it against the tree as it is now.** Reading tells you what a command says; running tells you what it answers today. Execute every extracted span with `sh -c` from the repository root. Report which spans pass before any work starts.

A criterion that is green today is one of two things. Say which:

- **A regression guard.** It must stay true, and its greenness is the point. `docs/contributing/development-workflow.md` asks for one of these for every red assertion, because a suite of only-red checks cannot detect its own absence.
- **A check that cannot fail.** It is green for a reason unrelated to the work, and it will be green whether or not the work happens. Flag each one, and say why.

Two shapes occur again and again, and you cannot see either of them when you read:

- **`! grep` on a path that possibly does not exist.** A negation succeeds when the file is missing, so `rm` satisfies it. Pair every negative grep with a positive one on the same path.
- **A negation of a whole command.** `! some-check fixture` is green when the fixture is absent. This is for the same reason that `127` and the error you expected both satisfy `! command`. Assert on the failure *text*, not on the exit code.

### 8. Name the cheapest path to green

For each criterion, find the least work that satisfies it. Compare that with the work that the issue actually asks for.

**A criterion that makes fabrication cheaper than the work is worse than a weak one, because it rewards the fabrication.** A weak criterion does not catch a defect; this kind pays for one. Look for a criterion that demands a runtime artifact from an issue whose deliverable is source. The only ways to make it green are to hand-write the artifact or to wait for another issue, and the first is cheaper.

Flag any criterion where the cheapest path is one of these:

- typing the string that the grep looks for, into a file that does nothing else;
- creating an empty file, or a file that contains only `exit 0`;
- hand-writing an artifact that a different issue must produce.

### 9. One run per suite

`git zhi verify` runs each criterion on its own, so two criteria that start the same suite run it two times. Group the extracted commands from `git-zhi verify <milestone> --dry-run` by the command before their first `|`, `&&` or `;`. Flag every suite that more than one criterion starts. Name each criterion, and the run time of the suite if you know it.

Suggest this fix. One criterion runs the suite. The suite declares a plan and fails when it judges fewer properties. Each property criterion greps the source of the test. A suite with no plan cannot safely drop its property criteria, because a deleted case then prints nothing and the suite still exits 0. Say so when you flag it.

## Presentation

Group findings by check. For each finding, give:
- The issue ID and title
- The problem (with specific evidence from the chain)
- The suggested action (split, merge, add criterion, add dependency edge)

Present all findings together. The caller (chain-review) decides how to show them to the user.

## Key Constraints

- **Every claim must cite evidence.** Refer to specific issue IDs, milestone names, and dependency edges. Never assert a problem without evidence from the chain data.
- **Read the actual chain.** Run `git zhi issue list --format json` and examine the output. Do not guess from issue titles alone.
- **Pushback is not blocking.** Present findings and options. The user decides whether to continue.
- **Scope is plan quality only.** This skill does not review spec correctness, PRD completeness, or report template validity.
