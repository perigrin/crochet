---
name: preflight
description: Internal infrastructure skill that runs before every crochet skill. It checks git-zhi availability and version, reads or creates the capabilities manifest, cross-checks it against the system-reminder skill list, reports pipeline orientation, and returns a capabilities map
user-invocable: false
---
<!-- ABOUTME: Internal infrastructure skill that runs at the start of every crochet skill invocation. -->
<!-- ABOUTME: Checks git-zhi availability and keeps the capabilities manifest at .claude/crochet/capabilities.json. -->

# crochet:preflight

**Internal skill.** Other crochet skills invoke this skill as their first step. It is not for direct invocation by users. A user who wants an explicit environment health check should use `crochet:verify` instead.

## Responsibilities

Preflight runs seven checks in this order:

1. **Check git-zhi availability and version.** Run `which git-zhi`. If it is not found, stop and tell the user to run `crochet:install`. If it is found, run `git zhi version` and take the first line (shaped `git-zhi <semver> (<os>/<arch>)`). Read the second whitespace-delimited field as the installed semver. Read `git_zhi_min_version` from `.claude-plugin/plugin.json`. Compare the two as a numeric triplet: major, then minor, then patch. If the installed version is **older** than the minimum, **warn and continue. Do not block**:

   > Installed git-zhi `<installed>` is older than the minimum `<minimum>` this Crochet version expects. Some `git zhi` commands may behave unexpectedly. Run `crochet:install` or `git zhi update` to upgrade.

   **Fail open:** if you cannot parse the version line, or if `git_zhi_min_version` is absent from `plugin.json`, skip the version comparison silently. A version-check failure must never block a skill.
2. **Read or create the capabilities manifest.** Read `.claude/crochet/capabilities.json`. If the file does not exist, scan for installed plugin skills to create it (see Manifest Creation below).
3. **Cross-check the manifest against the system-reminder skill list.** Compare the skills in the manifest with the skills in the current system-reminder. Additions and removals are both discrepancies.
4. **Update the manifest on a discrepancy.** If the cross-check finds a discrepancy, update the manifest and tell the user what changed (for example, "Detected superpowers:dispatching-parallel-agents is now available — updated capabilities manifest").
5. **Warn if you cannot write the manifest.** If the filesystem is read-only, or the write fails for any other reason, warn the user: "Cannot write capabilities manifest — using runtime-only detection for this session." Use in-memory detection for the rest of the session.
6. **Report pipeline orientation.** Run `git zhi status --format json`, and run `git zhi issue list --all --format json` to resolve soft boundaries. Report the position of the agent in the SDLC pipeline and the likely next gate. Use the inference table in the Pipeline Orientation section below. This output is advisory only. It never blocks, and it skips silently on any `git zhi status` error other than an empty chain. Before you run a `git zhi` write command (`issue add`, `issue edit`, `milestone add/edit`), consult `crochet:how-to-use-git-zhi` for the exact syntax and input mode.
7. **Return the capabilities map.** Make the capabilities map available to the calling skill, so that it can apply the conditional reference pattern (see Usage below).

## Manifest

The capabilities manifest is at `.claude/crochet/capabilities.json`. It is machine-specific: it records what plugins are installed on the machine of this user. It must be gitignored. When you create `.claude/crochet/` for the first time, add `.claude/crochet/capabilities.json` to `.gitignore`.

### Schema

```json
{
  "last_updated": "2026-03-28T14:30:00Z",
  "plugins": {
    "superpowers": {
      "installed": true,
      "skills": {
        "dispatching-parallel-agents": true,
        "systematic-debugging": true,
        "test-driven-development": true,
        "verification-before-completion": true,
        "simplify": true,
        "brainstorming": true
      }
    },
    "paad": {
      "installed": true,
      "skills": {
        "pushback": true,
        "alignment": true,
        "agentic-review": true,
        "agentic-architecture": true
      }
    }
  }
}
```

### Manifest Creation

When the manifest does not exist, scan these locations for installed plugin skills:

- **Superpowers:** `~/.claude/skills/` (look for skill directories by name)
- **PAAD:** `~/.claude/plugins/marketplaces/paad/plugins/paad/skills/`
- **Superpowers plugin cache:** `~/.claude/plugins/cache/superpowers-marketplace/`

Set `"installed": true` for a plugin if you find any of its skills. Set each skill entry to `true` if the skill file is on disk.

### Cross-Check Against system-reminder

The system-reminder lists the available skills at runtime. After you read the manifest, compare the `superpowers:*` and `paad:*` skill names in the system-reminder with the manifest entries. A skill can be in the system-reminder but not in the manifest, or in the manifest but not in the system-reminder. Each of these is a discrepancy: update the manifest and report the change.

**Crochet's own skills are not in the manifest on purpose. Do not add them.** Each one ships in this plugin, so it is always present, and there is nothing to detect. If a `crochet:*` skill is missing from the runtime list, the plugin itself did not load. Report that to the user as a finding. Do not record it as a capability.

So never guard a crochet sibling behind a capability check. The check cannot pass, and the guarded branch never runs. The `Otherwise` fallback then becomes a silent second implementation of what the sibling exists to hold. Invoke the sibling directly. The conditional pattern is for plugins that are possibly not installed, and crochet is always installed for itself.

## Fallback Behavior

If preflight cannot read or write the manifest (read-only filesystem, permission error, disk full), it uses in-memory detection for the current session:

1. Warn the user: "Cannot write capabilities manifest — using runtime-only detection for this session."
2. Build the capabilities map from the system-reminder skill list. Do not persist it.
3. Continue normally. All conditional reference checks in the calling skill use the in-memory map.

The fallback does not try the write again during the same session.

## Pipeline Orientation

The SDLC pipeline runs in strict order:

```
superpowers:brainstorming → crochet:assess → crochet:refinement →
crochet:chain-review → crochet:execute → crochet:review → crochet:postmortem
```

Preflight infers the position of the agent from the chain state. The **absence**
of chain state also has a meaning: the work is still in the pre-chain stages.

**Primary signal:** `git zhi status --format json`. It exits 0 even on an empty
chain. To resolve the soft boundaries, also consult `git zhi issue list --all
--format json`, whose entries carry a per-issue `state`. Do **not** use `git zhi
next` as the primary signal — it errors on an empty chain where `status`
degrades gracefully.

**Use `issue list --all`, not `list`.** Without `--all`, a completed milestone
lists nothing. With the wrong command, row 1 matches first and reports "No chain
yet" for a finished chain, so row 3 is never reached.

Through 0.6.0, the reason was that `--all` had no effect on the top-level `list`.
This was observed against a repository with three completed milestones and
twenty closed issues: `list --all` returned nothing, and `issue list --all`
returned the twenty. **That was fixed in 0.7.0, and both forms now return every
issue.** So the old conclusion, "adding a flag does not fix it; the command has
to change", is false on every version that this plugin supports.

The reason to keep `issue list --all` is now shape, not coverage. It returns a
bare JSON array, where `list` returns `{"issues": [...]}`. An orientation step
written against one and run against the other parses nothing and reports an
empty chain. That is the same row-1 misdiagnosis by a different route.

Evaluate these rows **in order** and report the first that matches:

| # | Chain state observed | Inferred position | Reported next gate |
|---|---|---|---|
| 1 | No milestone anywhere; `issue list --all` empty | Pre-chain (brainstorming → assess) | "No chain yet — next gate is `crochet:assess`, whose outcome is the acceptance" |
| 2 | Milestone exists; zero issues | Refinement pending | "Milestone exists but is empty — next gate is `crochet:refinement` to decompose it" |
| 3 | Milestone exists; an issue is `in-progress` | Mid-execute | "Executing issue `<title>` — continue `crochet:execute`" |
| 4 | Milestone exists; all issues closed; none `pending`/`in-progress` | Chain complete | "All issues closed — next gate is `crochet:review`, then `crochet:postmortem`" |
| 5 | Milestone exists; one or more issues `pending`; none `in-progress` | Chain built / ready to execute | "Chain ready — next gate is `crochet:chain-review`, then `crochet:execute` (`<N>` ready)" |
| 6 | Milestone exists, but JSON matches none of the above | Unknown | Skip orientation silently (fail open) |

Rows 3 and 4 are the unambiguous states. Row 5 merges "chain just built" and
"ready to execute" on purpose. You cannot tell them apart from `status` alone
(an all-`pending` chain always has `ready_count > 0`). So the single row keeps
the `chain-review`-then-`execute` phrasing visible and does not force a choice.
Row 6 is the explicit fallback for an unrecognized shape: never guess, never block.

Row 2 is new. It is the state that refinement leaves when it creates a milestone
before its issues exist. Previously, row 1 swallowed this state and reported "no
chain yet" for a milestone that plainly existed.

**Report facts alongside the inference.** Print the observed state next to the
inferred gate, for example:

```
Pipeline: milestone v0.1, 1 ready, 0 in progress, 0 closed
Next gate: crochet:chain-review, then crochet:execute
```

The agent can then see the basis and override a wrong inference.

## Usage by Downstream Skills

Downstream skills check preflight capabilities with this conditional reference pattern:

```markdown
**If `<skill>` is available** (check preflight capabilities):
  <delegate to the skill — follow it, do not reimplement>

**Otherwise:**
  <inline fallback behavior>
```

The pattern names the skill explicitly. The fallback is the simpler or current inline behavior. Downstream skills never reimplement what a plugin skill already provides.

## Key Constraints

- **Internal.** Preflight sets `user-invocable: false`, so it is not a slash command. Other crochet skills invoke it by name as their first step.
- **Lightweight and automatic.** Preflight is designed to be fast. It is not a thorough environment health check. That is the job of `crochet:verify`.
- **Never block on a discrepancy.** When you update the manifest, tell the user what changed and continue. Do not pause for confirmation.
- **Never reimplement plugin skills.** When a plugin skill is available, delegate to it. Describe what to do, not how to do it.
- **The version check and orientation are advisory.** The git-zhi version warning and the pipeline orientation both report information and continue. Neither ever blocks a skill, and both fail open. On a parse failure, a missing key, or an unexpected `git zhi status` shape, skip the affected report silently.
