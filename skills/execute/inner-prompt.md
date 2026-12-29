---
name: inner-prompt
description: Template for the Ralph Loop prompt that crochet:execute uses — crochet:execute fills it with issue data at runtime
---

<!-- ABOUTME: Template for the per-issue TDD prompt that crochet:execute fills and hands to a worker. -->
<!-- ABOUTME: Its variables come from the issue; its gate is /simplify and the issue's acceptance criteria. -->

# Inner Loop Prompt Template

`crochet:execute` fills this template with data from the current issue.
Variables have `{{double braces}}`.

---

Execute issue {{issue_id}}: {{issue_title}}

## Acceptance Criteria

{{acceptance_criteria}}

## Context Files

{{context_paths}}

## Review Findings to Address

{{review_findings}}

## Instructions

1. Run `git zhi issue show {{issue_id}}` to read the full issue.
2. Examine `git log --oneline -10` and `git diff` for work from previous iterations.
3. If there are review findings above, address them first, before new work.
4. Follow TDD strictly:
   a. Write a failing test for the next AC item that no test covers.
   b. Run the test. Make sure that it fails for the right reason.
   c. Write the minimum implementation that makes it pass.
   d. Run all tests. Make sure that they pass.
5. After the tests pass, run: /simplify
6. If the simplifier finds issues, fix them and run the tests again.
7. Commit with a descriptive message. Every iteration must leave committed state.
8. Never squash or amend. The commit history is the iteration history.
9. Go to the next AC item.

## Completion

When ALL of the following are true:
- At least one test covers each acceptance criterion
- You addressed all review findings (if any)
- All tests pass
- /simplify gives zero findings
- You committed the changes

Then output: ISSUE_COMPLETE
