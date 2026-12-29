---
name: import
description: Assisted ticket import from external trackers — reads ticket data from sync plugin stdout, proposes chain placement with dependencies and urgency, presents for user review
---

<!-- ABOUTME: Imports tickets from an external tracker and proposes where each one sits in the chain. -->
<!-- ABOUTME: Reads sync-plugin output; GitHub has its own procedure in github.md beside this file. -->

## Prerequisites

Before you continue, run `which git-zhi` to verify that `git-zhi` is available. If it is not found, run `crochet:install` to set it up.

# crochet:import

This skill reads an external ticket, in the stdout format of the sync plugin. It proposes chain placement with dependencies, urgency, and labels. It presents the enriched issue for the user to review before creation.

## Trigger

The user wants to import a ticket into the chain: "import LOPS-142" or "add this Jira ticket."

## Process

### Step 1: Fetch Ticket Data

Run the applicable sync plugin to get the ticket as zhi YAML:

```bash
git zhi jira LOPS-142
```

This command writes the issue YAML to stdout. Parse it to get the raw ticket data (title, description, priority, assignee).

### Step 2: Analyze Chain State

Read the existing chain:

```bash
git zhi list --format json
```

For each existing issue, note its `context.paths` and current state.

### Step 3: Propose Chain Placement

Base the proposal on the content of the ticket and the existing chain:

- **Dependencies:** Infer the likely file paths of the ticket from description keywords and any explicit file references. Compare them with the `context.paths` of existing issues. Issues with paths that overlap are dependency candidates. Present them ranked by strength of overlap.
- **Urgency:** Map it from the tracker priority. Jira "Critical"/"High" → `high`, "Medium" → `normal`, "Low" → `low`.
- **Label:** Suggest one from the tracker project prefix (e.g., Jira project "LOPS" → label "LOPS").
- **Context paths:** Infer them from the description, or ask the user.

### Step 4: Present for Review

Show the enriched issue YAML with the proposed values highlighted:

```
Proposed issue from LOPS-142:

  title: "Extract config service"
  urgency: high          ← from Jira priority "High"
  labels: ["LOPS"]       ← from Jira project
  assigned: "dev-a"      ← from Jira assignee
  blocked_by: [019444a3] ← path overlap with "Implement config loader"

  ## Context
  - paths: internal/config/          ← inferred from description
  - commands: go test ./internal/config/...

  Accept? [y]es, [e]dit, [s]kip
```

### Step 5: Create Issue

When the user accepts, create the issue with a positional title and `--body`. The
body holds everything below the `---` frontmatter. `title` and `milestone` become
the positional title and the `--milestone` flag. `issue add` requires a title and
has no working stdin/batch form, so create one issue for each invocation:

```bash
git zhi issue add "<title>" --milestone "<milestone>" --body "<body>"
```

Capture the id of the new issue from the output. After creation, wire any inferred
dependencies with `git zhi issue edit <id> --block <other-id>`, where `<id>` blocks
`<other-id>`. The add-time `--after`/`--before` flags work too.

If the user chose edit, let the user modify the title and body before you create
the issue.

## Key Constraints

- The import skill is opt-in. The sync plugin works without it.
- For every proposed value, explain the reason for it (mapped from X, inferred from Y, overlaps with Z).
- The user has the final say on every field. The skill proposes and the human decides.
- If dependency inference is uncertain, present the candidates ranked by confidence. Do not wire dependencies silently.
