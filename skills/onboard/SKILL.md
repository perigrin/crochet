---
name: onboard
description: Automates the onboard procedure. Runs the full git-zhi adoption walkthrough and gets human approval at each decision point
---

<!-- ABOUTME: Runs the git-zhi adoption walkthrough on a repository, with approval at each decision. -->
<!-- ABOUTME: procedure.md beside this file gives the commands and the rollback for each step. -->

## Prerequisites

Before you continue, run `which git-zhi` to make sure that `git-zhi` is available. If it is not found, run `crochet:install` to set it up.

# crochet:onboard

This skill executes the onboard procedure step by step, with human approval at each decision point. You can verify and reverse each step independently.

## Trigger

The user wants to adopt git-zhi in an existing repository: "set up zhi", "onboard this repo", "bootstrap this project."

## Process

Execute the steps in order. At each step, do this sequence:

1. Explain what will happen.
2. Ask for approval.
3. Execute the step.
4. Verify the result.
5. Report the result.

`procedure.md`, next to this file, gives the full commands for each step. This file gives the decisions and the order.

### Step 1: Assess Current State

Check what exists:
- `ls docs/` — documentation structure?
- `git zhi issue list --all --format json` — existing zhi state? (`[]` means none)
- `git log --oneline -5` — active repository?
- `cat CONTRIBUTING.md 2>/dev/null` — existing contributor docs?
- `cat CLAUDE.md 2>/dev/null` — existing agent config?

Report the findings and ask: "Ready to proceed with scaffolding?"

### Step 2: Scaffold Documentation

Run `git zhi docs init` to create the canonical `docs/` directory structure and living documents.

Then, fit the scaffold to this repo before you verify it. The scaffold is a
template. If you ship it unread, the repo can assert things about itself that
were never true of it.

1. **Fit the contributing docs.** `docs/contributing/coding-conventions.md` and
   `development-workflow.md` arrive with a description of git-zhi's own Go build.
   Rewrite them for this repo, or delete them. Give each one a non-empty
   `covers:` that names the paths it describes. Without it, `git zhi docs health`
   cannot see the document drift.
2. **Prune the Short Links.** `docs init` writes six links into
   `CONTRIBUTING.md`, but git does not track empty directories. Thus, a link to a
   directory that has no files is dead on the first clone. Remove the links whose
   directories hold no files. Restore a link when its directory has a file.
3. **Commit before verifying** — run `git commit` on the scaffold first. The
   check reads the working tree. Thus, a clean result over uncommitted files says
   nothing about what a collaborator will get.

**Verify:** `git zhi docs check` passes, from a fresh clone rather than only here.
**Rollback:** after the scaffold commit, run `git revert <scaffold-commit>`. Before that commit, follow the rollback in `procedure.md` Step 2.

### Step 3: Bootstrap History

This is the key step. It converts the existing git history into zhi issues.

1. Ask: "What ticket prefix does your team use? (e.g., LOPS-, PROJ-, or none)"
2. Preview: `git zhi historian --title-match "<prefix>*" --label <team> --dry-run`
3. Show the preview: how many commits are mapped, how many are unmapped, and the estimated issue count.
4. Ask: "Does this look right? Proceed with import?"
5. Execute: `git zhi historian --title-match "<prefix>*" --label <team>`

**Verify:** `git zhi historian status` shows expected coverage.
**Rollback:** purge only the issues that the historian created, as `procedure.md` Step 3 shows. Issues made by hand stay.

### Step 4: Check Coverage

Run `git zhi historian status` and examine these points:
- What percentage of commits are mapped?
- Any low-coherence clusters?
- Any unmapped commits worth triaging?

If the coverage is acceptable, continue. If it is not, offer `git zhi historian triage` for interactive resolution.

### Step 5: Configure Sync (Optional)

If the team uses an external tracker, do these steps:

1. Ask: "What tracker do you use? (Jira, GitLab, Linear, or none)"
2. For Jira, collect the URL, email, and token.
3. Configure: run `git config zhi.sync.jira.url <url>`, `git config zhi.sync.jira.email <email>`, and `git config zhi.sync.jira.token <token>`.
4. Preview: `git zhi jira sync --dry-run`
5. Ask: "Does this look right? Enable sync?"

**Verify:** The dry-run shows the expected matches.
**Rollback:** `git config --remove-section zhi.sync.jira` to unconfigure.

### Step 6: Verify Baseline

If sanbao is installed, run `git zhi sanbao <milestone>`. Make sure that the telemetry gives sensible numbers.

Check: Does speed make sense? Is MPG reasonable? Does the fever chart reflect reality?

If sanbao is not installed, skip this step and write a note.

### Step 7: Start Working

```bash
git zhi next
```

The chain is live. Show the first recommended issue. Explain the workflow: pick up issue, start, work, done, next advances.

## Key Constraints

- **Every step asks for approval.** Make no silent mutations.
- **Every step has verification.** If verification fails, stop and explain.
- **Every step has rollback instructions.** The user can undo any step independently.
- **A human can execute this procedure from the terminal without Crochet.** The skill automates the procedure. It does not replace it. Every command in this list works standalone.
