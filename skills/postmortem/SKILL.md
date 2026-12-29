---
name: postmortem
description: Generate a mandatory process retrospective at milestone completion — structured analysis of what worked, what didn't, what surprised us, and what to do differently
---

<!-- ABOUTME: Writes the milestone retrospective to docs/postmortems/ before the milestone completes. -->
<!-- ABOUTME: Uses the five-question framework and audits where a person had to act. -->

# crochet:postmortem

This skill is required at milestone completion. It produces a process retrospective, not a bug report. Its model is Esther Derby's retrospective framework.

## Trigger

Start when all issues are done, the resolution command passed, and verify is clean. Invoke this skill before `git zhi milestone edit --state complete`.

## Preflight

Invoke `crochet:preflight` as the first step. Use the returned capabilities map for all conditional checks below.

## Verification

**If `superpowers:verification-before-completion` is available** (check preflight capabilities):
  Invoke it now, before data gathering. Follow it. Do not reimplement it.

**Otherwise (not available):**
  Note that verification-before-completion is unavailable. Gather the available
  data sources. Note each missing source in the postmortem output.

## Data Gathering

Collect all inputs with `git zhi` CLI commands:

```bash
# Issues in this milestone
git zhi issue list --milestone <name> --format json

# Milestone telemetry (speed, MPG, buffer, fever chart, forecast)
git zhi milestone show <name> --format json

# Verification results
git zhi verify <name> --format json

# Documentation health
git zhi docs health --format json

# Engineering metrics (if sanbao available)
git zhi sanbao <name> --format json

# Commit messages for sentiment context
git log <session-sha-ranges>
```

If a plugin is not on `$PATH`, skip its data and add a note in the postmortem.

## Postmortem Structure

Generate a markdown document with a structure of five questions:

### 1. What worked well?

Analyze the data for positive signals:

- **Clean execution:** Issues with low commit counts (below the MPG average), no reopens, and ACs that passed the first time. Name the specific issues.
- **Accurate decomposition:** Issues that did not need a split, a merge, or a cancellation. Was the issue size correct?
- **Successful parallelization:** Workers that operated independently without merge friction. Were the path predictions accurate?
- **Effective quality gates:** Did the negative scenarios from the SQE agent catch problems? Did verify find regressions before manual review?

### 2. What didn't work?

Analyze the data for negative signals:

- **Worker struggles:** Issues with high commit counts (above 2x MPG), negative sentiment trajectories, reopened issues, session abandonment. What made them hard?
- **Decomposition errors:** Issues that were split or merged mid-milestone, undeclared coupling that lineage showed, and cancelled issues that were scope mistakes.
- **Forecast misses:** Predicted and actual completion time. Explain *why* the forecast was wrong, not only that it was. Was the critical chain longer than expected? Did parallelization not occur?
- **Quality gaps:** ACs that passed but must not have passed (false positives), regressions found late, doc drift.

### 3. What puzzles us?

Flag patterns that you did not expect:

- Issues that were easy on paper but hard in practice (or the opposite)
- Anomalous telemetry: speed changes mid-milestone, sudden MPG spikes
- Lineage surprises: coupling that nobody anticipated
- Sentiment anomalies without an obvious cause

### 3.5. Where did a human have to act, and what would have let the agent proceed?

This is the autonomy audit. Crochet exists to maximise the autonomy of agents
that deliver software in collaboration with a human. So each point where the loop
stopped for a person is a defect to remove by engineering, not a fact to record.

Ask this question about each interruption:

- **Reopen cycles and stuck issues** — what did the agent not have that a human
  supplied?
- **Readiness checks that stopped and asked** — could the repository answer the
  question? If it could, the gate should have answered it.
- **Permissions and refusals** — a denied tool call is friction with a cause.
- **Escalations** — the agent handed up a judgment call. Was it really the
  human's call, or did it only seem so from the inside?

**Not every interruption is a defect.** Collaboration is the goal. The protocol
reserves some judgments for a human: the direction of the repository, a decision
to decline, an override. When a human makes such a judgment, the system works. The
audit separates friction from collaboration. It does not count every human
touch as waste.

**The actor telemetry is not the source, yet.** Worker identity puts a `human:`
or `agent:` prefix on the actor of a transition. This looks like the correct
signal, but it is not. The prefix records whether `ZHI_ACTOR` was set on that
`git zhi` command, not who acted. `ZHI_ACTOR` carries the worker token that the
dispatch of execute mints. So refinement, chain-review and a backfilling review
all write transitions without one. An audit that uses the prefix today would
report every agent action as a human interruption. Ask the question of the
session instead. Use the query when identity discipline reaches every skill
that writes a transition.

### 4. What will we change?

Propose concrete process changes that someone can act on:

- **Decomposition improvements:** "Issues touching package X averaged 12 commits versus 4 for other packages — consider thinner slices in X-heavy milestones"
- **Convention changes:** "The SQE agent's negative scenarios caught 2 regressions — maintain this practice" or "Issue steps were too prescriptive and the agent had to deviate — use lighter steps"
- **Tooling observations:** "The frontmatter library returns `[]byte` not `io.Reader` — add to coding conventions"
- **Estimation corrections:** "Critical chain was underestimated by 30% due to undeclared coupling — decomposer should flag shared config files"

Make each recommendation specific enough that a future `crochet:refinement` run can act on it.

## Output

Write the postmortem to the archive first. Always do this write. It makes the
retrospective durable:

```bash
mkdir -p docs/postmortems
cat > docs/postmortems/<milestone>.md <<'EOF'
# Milestone <name> Postmortem

## What Worked Well
...

## What Didn't Work
...

## What Puzzles Us
...

## Where A Human Had To Act
...

## What Will We Change
...

---
Generated by crochet:postmortem on <date>
Data sources: issue list, milestone telemetry, verify results, docs health, sanbao report
EOF
```

`mkdir -p` is not redundant. `git zhi docs init` creates `docs/postmortems/`,
but git does not track empty directories. So the first clone of a scaffolded
repo does not have that directory.

Then attach the postmortem to the milestone, but only if the installed binary
supports the flag. The flag exists at git-zhi HEAD and not in every released
build. So probe; do not assume:

```bash
if git zhi milestone edit --help 2>&1 | grep -q -- '--postmortem'; then
  git zhi milestone edit <name> --postmortem - < docs/postmortems/<milestone>.md
fi
```

Note the sentinel. `--postmortem` takes a value, and `-` makes it read stdin.
A bare `--postmortem` before a heredoc consumes the next argument instead. Because
of this, every postmortem that this skill wrote was silently lost.

## Constraints

- The postmortem is about **process**, not product. Verify, sanbao, and docs handle code quality. The postmortem asks: how well does our way of working hold up?
- Do not propose specific documentation updates. That is the concern of the technical writer.
- Make every claim reference specific data (issue IDs, metric values, commit counts).
- Make recommendations that someone can act on. "Do better" is not a recommendation.
- Write it so that a person who did not run the milestone can read it in one sitting. Include the five questions, the audit and the data behind them, and nothing that a reader would skip.
