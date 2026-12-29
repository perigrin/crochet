---
name: onboard-procedure
description: Procedure that a human can execute to adopt git-zhi. A step-by-step walkthrough from a blank repo to a working chain
---

<!-- ABOUTME: The git-zhi adoption procedure that a person can run by hand, step by step. -->
<!-- ABOUTME: crochet:onboard automates it; each step has a verify and a rollback. -->

# git-zhi Onboard Procedure

This is a step-by-step procedure to adopt git-zhi in an existing repository. Every step works from the terminal without Crochet. The `crochet:onboard` skill automates this sequence.

## Prerequisites

- `git-zhi` on `$PATH`
- Optional: `git-zhi-historian`, `git-zhi-docs`, `git-zhi-sanbao`, `git-zhi-jira`

## Step 1: Assess Current State

```bash
ls docs/                           # existing documentation?
git zhi issue list --all --format json   # existing zhi state? [] means none
git log --oneline -5               # active repository?
cat CONTRIBUTING.md 2>/dev/null    # contributor docs?
```

**Decision point:** If the list is not `[]`, someone onboarded this repo before. Ask whether to continue (extend) or to start fresh.

**Warning:** To start fresh deletes every issue in the chain, including issues made by hand. Do it only when the user says so. Purge each issue through the CLI:

```bash
git zhi issue list --all --format json | jq -r '.[].id' |
  while read -r id; do git zhi issue edit "$id" --purge --yes; done
```

## Step 2: Scaffold Documentation

```bash
git zhi docs init
```

This command creates the `docs/` directory structure and living documents. It keeps the existing `CONTRIBUTING.md` content.

**Fit the scaffold to your repo before verifying.** `docs init` writes a
template, not a description of your project.

```bash
# 1. The contributing docs describe git-zhi's Go build. Rewrite or remove them,
#    and give each a non-empty covers: naming the paths it describes.
$EDITOR docs/contributing/coding-conventions.md docs/contributing/development-workflow.md

# 2. Prune Short Links whose directories hold no files. Git does not track
#    empty directories, so those links are dead on the first clone.
$EDITOR CONTRIBUTING.md

# 3. Commit before verifying. The check reads the working tree, so a clean
#    result over uncommitted files says nothing about what a collaborator gets.
git add docs/ CONTRIBUTING.md && git commit -m "Scaffold and fit docs/"
```

**Verify:**
```bash
git zhi docs check
# Expected: exit code 0, no structural issues
```

**Rollback:** the command depends on whether the scaffold is committed.

```bash
# After the scaffold commit:
git revert <scaffold-commit>

# Before it: see what docs init changed
git status --short docs/ CONTRIBUTING.md
git restore <path>          # for each path marked M: docs init changed a tracked file
git clean -n docs/ CONTRIBUTING.md   # lists the paths marked ??: files that docs init added
```

`git restore` takes only tracked paths, so give it only the paths marked `M`. `git clean -n` only lists files. Read the list, because it also shows untracked files that you made. Then remove the scaffold's files with `git clean -f <path>`.

## Step 3: Bootstrap History

Find the convention that your team uses for ticket references in commit messages.

**Preview first (always):**
```bash
# If your team uses ticket prefixes in commits (e.g., [LOPS-123])
git zhi historian --title-match "LOPS-*" --label LOPS --dry-run

# If no ticket convention
git zhi historian --dry-run
```

Examine the output: commit count, estimated issues, mapping coverage.

**Execute:**
```bash
git zhi historian --title-match "LOPS-*" --label LOPS

# Or without ticket matching
git zhi historian --label <your-team-name>
```

**Verify:**
```bash
git zhi historian status
# Expected: >80% coverage with ticket prefixes, 40-70% without
```

**Rollback:** purge only the issues that the historian created. The historian sets `source` on each issue to `single-commit`, `cluster`, `ticket-ref` or `tracker-match`. Issues made by hand have no `source`, so they stay.

```bash
# WARNING: destructive — permanently deletes the imported issues
git zhi issue list --all --format json |
  jq -r '.[] | select(.source == "single-commit" or .source == "cluster" or .source == "ticket-ref" or .source == "tracker-match") | .id' |
  while read -r id; do git zhi issue edit "$id" --purge --yes; done
```

## Step 4: Triage Unmapped Commits (Optional)

If the coverage is below your threshold, run this command:

```bash
git zhi historian triage
```

Interactive mode shows the unmapped commit clusters one at a time. For each cluster, select one of these options:
- `[a]ssign` to an existing issue
- `[n]ew issue` to create a standalone issue
- `[s]kip` to leave unmapped
- `[m]erge` with an adjacent cluster
- `[q]uit` to stop triaging

Triage is incremental. You can quit and continue later.

## Step 5: Configure Tracker Sync (Optional)

If your team uses Jira, configure the sync:

```bash
# Configure credentials
git config zhi.sync.jira.url "https://yourcompany.atlassian.net"
git config zhi.sync.jira.email "your@email.com"
git config zhi.sync.jira.token "<api-token>"

# Configure state mapping
git config zhi.sync.jira.state.done "Done"
git config zhi.sync.jira.state.in-progress "In Progress"
git config zhi.sync.jira.state.cancelled "Won't Do"

# Configure identity mapping
git config zhi.sync.jira.actor.perigrin "chris.prather@example.com"

# Preview sync
git zhi jira sync --dry-run
```

Examine the dry-run output for unexpected matches or conflicts.

**Execute:**
```bash
git zhi jira sync pull | git zhi issue edit --batch   # pull Jira metadata
git zhi jira sync push                                 # push state changes
```

**Rollback:**
```bash
git config --remove-section zhi.sync.jira
```

## Step 6: Enrich from Tracker (Optional)

If the historian issues have tracker IDs and you want Jira metadata, run this command:

```bash
git zhi jira enrich <milestone>
```

This command adds Jira titles, descriptions, and assignees to the issues that the historian created.

## Step 7: Verify Baseline

Make sure that the telemetry makes sense:

```bash
git zhi milestone show
# Review: speed, MPG, fever chart

# If sanbao is installed:
git zhi sanbao <milestone>
# Review: DORA metrics, sentiment, complexity
```

**Sanity checks:**
- Does speed (issues/week) match your intuition?
- Is MPG (commits/issue) reasonable for your commit discipline?
- Does the fever chart color match your sense of the milestone's health?

## Step 8: Start Working

```bash
git zhi next
```

The chain is live. Use this recommended workflow:

```bash
git zhi next                           # what should I work on?
git zhi issue edit <id> --state start  # start working
# ... do your work, commit normally ...
git zhi issue edit <id> --state done   # mark complete
git zhi next                           # HEAD advances
```

For parallel work with agents, use these commands:

```bash
git zhi list --ready                   # what can run in parallel?
git zhi next --actor "agent:claude"    # per-worker scheduling
```

## Summary

| Step | Command | Required | Reversible |
|------|---------|----------|------------|
| 1. Assess | `ls`, `git log` | yes | N/A (read-only) |
| 2. Scaffold | `git zhi docs init` | yes | `git checkout` |
| 3. Bootstrap | `git zhi historian` | yes | delete refs |
| 4. Triage | `git zhi historian triage` | no | skip/quit |
| 5. Sync config | `git config zhi.sync.*` | no | `--remove-section` |
| 6. Enrich | `git zhi jira enrich` | no | re-run historian |
| 7. Verify | `git zhi milestone show` | yes | N/A (read-only) |
| 8. Start | `git zhi next` | yes | N/A (read-only) |
