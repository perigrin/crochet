---
name: import-github
description: Import GitHub Issues into git-zhi. Fetches issues and native dependencies with the gh CLI, maps fields, presents them for review, and creates issues with two-pass dependency wiring
---

<!-- ABOUTME: Imports GitHub issues into git-zhi with the gh CLI, in two passes: issues, then dependencies. -->
<!-- ABOUTME: Keeps a mapping from GitHub numbers to zhi UUIDs so that a re-run resumes. -->

## Prerequisites

Before you continue, do these steps:
1. Make sure that `git-zhi` is available: `which git-zhi`. If it is not found, run `crochet:install`.
2. Make sure that the `gh` CLI is available: `which gh`. If it is not found, report: "gh CLI not found — install from https://cli.github.com"
3. Make sure that `gh` is authenticated: `gh auth status`. If this command fails, report: "gh auth status failed — run 'gh auth login' first"

# crochet:import --source github

This skill imports GitHub Issues into git-zhi, with milestones, labels,
assignees, and native dependency relationships. It uses the `gh` CLI for all
GitHub interaction, with no Go code or direct API calls.

## Trigger

The user says "import from GitHub," "import GitHub issues," or "import GitHub
milestone," or runs `crochet:import --source github`.

## Process

### Step 1: Identify Source

Ask the user for the import scope. Accept one of these:

- A GitHub milestone name: e.g., "v2.0"
- A GitHub label: e.g., "sprint-23"
- Specific issue numbers: e.g., "1,2,3"
- All open issues (no filter)

Find the repository from the current git remote:
```bash
gh repo view --json nameWithOwner -q '.nameWithOwner'
```

### Step 2: Fetch Issues

```bash
gh issue list --milestone "<milestone>" --state all --json number,title,body,state,labels,milestone,assignees --limit 0
```

Set the filter flags for the source type from Step 1:
- `--milestone "<name>"` for milestone imports
- `--label "<name>"` for label imports
- No filter flags for "all open" (add `--state open`)
- For specific issue numbers, fetch each issue individually:
  `gh issue view <number> --json number,title,body,state,labels,milestone,assignees`

Parse the JSON output. If the result set has more than 100 issues, warn
the user and give the count. Ask for confirmation before you continue.

### Step 3: Fetch Dependencies

For each issue, fetch the native GitHub dependency data through the REST API.
The dependency endpoints require a versioned API header (GA August 2025):

```bash
gh api -H "X-GitHub-Api-Version: 2026-03-10" repos/{owner}/{repo}/issues/{number}/dependencies/blocked_by
gh api -H "X-GitHub-Api-Version: 2026-03-10" repos/{owner}/{repo}/issues/{number}/dependencies/blocking
```

Build a dependency graph from the responses.

**Cross-repo handling:** GitHub supports cross-repo blocking. If a
dependency points to an issue in a different repository, skip it. Give this
warning: "Skipping cross-repo dependency: {owner}/{repo}#{number} — only
intra-repo dependencies are imported."

**API errors:** An older GitHub Enterprise instance without dependency support
returns 404 from the dependency endpoints. If they return 404, continue without
dependencies. Give this warning: "GitHub dependency API not available —
importing issues without dependency data."

### Step 4: Map Fields

Apply these field mappings from GitHub to zhi:

| GitHub Field | Zhi Field | Mapping |
|---|---|---|
| `title` | `title` | Direct |
| `body` | `body` | Direct |
| `state` (open) | `state` | `pending` |
| `state` (closed) | `state` | `done` |
| `labels[].name` | `labels` | Direct (array) |
| `milestone.title` | `milestone` | Direct (create if needed) |
| `assignees[0].login` | `assigned` | `human:<login>` |
| `number` | `tracker_id` | `github:<owner>/<repo>#<number>` |
| `blocked_by` deps | `blocked_by` | Map via issue number to zhi UUID |
| `blocking` deps | `blocks` | Map via issue number to zhi UUID |

### Step 5: Check Mapping File

If `.git/zhi-sync/ghi-mapping.json` exists, load it:

```json
{
  "repo": "owner/repo",
  "issues": {
    "42": "019d0891-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "43": "019d0892-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  }
}
```

If the file exists but the `repo` field does not match the current
repository, warn the user. Ask whether to proceed, because this imports a
different repo into the same zhi chain.

Skip each GitHub issue number that is already in the mapping, because it was
imported before. Count these as "already imported" in the summary.

### Step 6: Create Milestone (if needed)

If the GitHub milestone maps to a zhi milestone that does not exist, create it:

```bash
git zhi milestone add "<milestone name>"
```

If the GitHub milestone has a due date, set it:

```bash
git zhi milestone edit "<milestone name>" --due <YYYY-MM-DD>
```

If the zhi milestone already exists, report it as "exists" in the summary.

### Step 7: Present for Review

Show the proposed import to the user:

```
Import from github.com/<owner>/<repo> milestone "<name>":

  #42  "Fix login timeout"         -> pending, milestone: v2.0, labels: [bug]
  #43  "Add password reset"        -> pending, milestone: v2.0, blocked_by: #42
  #44  "Update auth docs"          -> done, milestone: v2.0, blocked_by: #43
  --   #45 "Already imported"       (skipped — already in mapping)

  3 issues to import (1 already imported, skipped)
  1 milestone (v2.0 — exists)
  2 dependency edges
  1 cross-repo dependency skipped

  Accept? [y]es, [e]dit, [s]kip
```

If the user chooses **edit**, let them change the proposed issues before you
continue. They can remove issues, change field mappings, or adjust dependencies.

If the user chooses **skip**, stop and make no changes.

### Step 8: Create Issues (Two-Pass)

**Pass 1 — Create issues:**

Create each accepted issue with this command:
```bash
git zhi issue add "<title>" --body "<body>" --milestone "<ms>"
```

To get the UUID of the new zhi issue, add `--format json` to the command.
Read the `id` of the array's one element. Do not use the text line "Created XXXXXXXX:
<title>", because its eight characters are a short id. Record the full UUID in
the mapping, with the GitHub issue number as the key.

After you create the issue, set the additional fields that `issue add` does
not support as flags:
```bash
# Set labels
git zhi issue edit <uuid> --label "<label>"

# Set assignee
git zhi issue edit <uuid> --assign "human:<login>"

# Set the tracker ID (every imported issue)
echo '{"issue_id":"<uuid>","fields":{"tracker_id":"github:<owner>/<repo>#<number>"}}' |
  git zhi issue edit --batch

# Set state to done for closed GitHub issues
ZHI_ACTOR=agent:import-<run-id> git zhi issue edit <uuid> --state start
ZHI_ACTOR=agent:import-<run-id> git zhi issue edit <uuid> --state done --force
```

`issue edit` has no flag for the tracker ID, so set it through `--batch`, which
reads one JSON operation from stdin.

A closed issue needs `--force` on `--state done`, and on that command only.
Without it, git-zhi refuses with `cannot mark done: session has 0 commits`. The
work happened outside this repository's sessions, so a session with no commits
is correct here. Do not add `--force` to `--state start`: there it overrides
`wip_limit`. If git-zhi refuses the start for `wip_limit`, stop and ask the
user. Observed on 0.8.0.

Do the start and the done for one issue before the next issue. git-zhi lets one
actor hold one issue in progress.

**Pass 2 — Wire dependencies:**

For each dependency edge in the graph, find the zhi UUIDs of the source and
the target in the mapping file. Then, wire the edge:

- GitHub `blocked_by` (issue X is blocked by issue Y):
  `git zhi issue edit <X-uuid> --after <Y-uuid>`
- GitHub `blocking` (issue X blocks issue Y):
  `git zhi issue edit <X-uuid> --block <Y-uuid>`

A dependency target is not in the mapping if it is not in the import set and
was not imported before. In that case, skip the edge. Give this warning:
"Skipping dependency: #{number} not in mapping — import it first or wire
manually."

### Step 9: Update Mapping

Write the updated mapping to `.git/zhi-sync/ghi-mapping.json`:

```bash
mkdir -p .git/zhi-sync
```

Write the JSON file with the `repo` field and all issue mappings. Include the
previously imported issues and the newly created issues.

### Step 10: Report

Output a summary:

```
Import complete from github.com/<owner>/<repo>:

  Created: 3 issues
  Skipped: 1 (already imported)
  Dependencies wired: 2
  Dependencies skipped: 1 (cross-repo)
  Milestone: v2.0 (existed)

  Mapping file: .git/zhi-sync/ghi-mapping.json (4 entries)
```

## Error Handling

| Error | Action |
|---|---|
| `gh` not installed | Report with the install URL, then stop |
| `gh` not authenticated | Report with the `gh auth login` command, then stop |
| GitHub API rate limit | Report the error from `gh api`. Suggest a retry later |
| Dependency API returns 404 | Warn, then continue without dependencies |
| Issue in mapping but deleted on GitHub | Skip with a warning during a re-run |
| Dependency target not in mapping | Skip the edge with a warning. Suggest manual wiring |
| Cross-repo dependency | Skip with a warning |
| `git zhi issue add` fails | Report the error, then continue with the remaining issues |
| Mapping file repo mismatch | Warn, then ask the user to confirm |

## Key Constraints

- Do all GitHub interaction through the `gh` CLI. Never call the GitHub API directly.
- Do all zhi interaction through the `git zhi` CLI. Never access refs directly.
- The mapping file is the source of truth for import idempotency.
- Set the TrackerID (`github:<owner>/<repo>#<number>`) on every imported issue.
- Wire dependencies in a second pass, after all issues exist.
- The user reviews and approves the import before you create any issues.
- Cross-repo dependencies are explicitly out of scope.

## Integration

- **crochet:import** is the parent skill. This file is the GitHub-specific subskill.
- You can run **crochet:refinement** after the import to add TDD structure and AC to the imported issues.
- **crochet:execute** can then execute the imported chain.
