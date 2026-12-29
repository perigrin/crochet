---
name: alignment
description: Internal coverage lens used by chain-review — verifies that refinement output covers the PRD completely without scope creep, checking requirements coverage, scope compliance, and dependency direction
user-invocable: false
---

<!-- ABOUTME: Internal skill that crochet:chain-review invokes to verify refinement output against its PRD. -->
<!-- ABOUTME: Performs requirements coverage, scope compliance, and dependency direction checks. -->

## Prerequisites

Before you continue, run `which git-zhi` to verify that `git-zhi` is available. If it is not found, run `crochet:install` to set it up.

# crochet:alignment

**Internal skill.** `crochet:chain-review` calls this skill. Users are not intended to invoke it directly.

This skill verifies that refinement output is aligned with the PRD that it came from. It checks that requirements are fully covered and that no phantom features were introduced. It also checks that dependency edges reflect actual technical constraints.

## Trigger

`crochet:chain-review` invokes this skill internally after refinement produces output:

- `crochet:alignment refinement <spec-file>` — refinement output vs PRD
- `crochet:alignment refinement <spec-file> paad` — the same, when chain-review runs `paad:alignment` over the spec and the rendered chain (its Step 2.6). Checks 1 and 2 then belong to that skill, and this lens runs checks 3 and 4 only. To run them in both places would run the same comparison twice.

## Context: Coverage Lens — Refinement vs PRD

This lens verifies that the output of `crochet:refinement` covers the PRD completely without scope creep.

### Input

1. **Intent:** The PRD or spec file that was the input to refinement
2. **Action:** The chain state that refinement produced — `git zhi issue list --format json` filtered to the milestone

### Checks

Checks 1 and 2 compare two documents, which `paad:alignment` already does. Run them here only when you are called without `paad`. Checks 3 and 4 need the codebase and the structure of the issues, which a document comparison cannot see. Thus always run them.

1. **Requirements coverage:** Check that at least one issue addresses each requirement in the PRD. Flag uncovered requirements.
2. **Scope compliance:** Check that each issue in the chain traces back to a stated requirement. Flag phantom features (scope creep).
3. **Dependency direction:** Do dependency edges reflect actual technical constraints? If issue B depends on issue A, does the codebase confirm that the work of A must precede the work of B?
4. **Acceptance criteria completeness:** Do positive and negative scenarios exist for each issue? (SQE agent should have added negatives.)

### Presentation

Present the findings in dependency order: missing requirements first (root causes), then orphaned tasks (symptoms). Present one finding at a time, with options.

## Key Constraints

- **Alignment is structural, not semantic.** Check that things that should correspond do correspond. Do not evaluate whether the plan is good. Evaluate whether it matches its inputs.
- **Read the actual data.** Run the commands, inspect the JSON output, and check the file paths. Do not guess from titles.
- **Coverage is quantitative.** Report actual numbers (e.g. 87% coverage, 54 unmapped, 3 outliers). Do not say "most requirements are covered". Say exactly how many.
- **This skill is internal.** `crochet:chain-review` calls it. Users do not invoke it directly.
