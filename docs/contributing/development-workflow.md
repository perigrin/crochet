---
stability: 2
covers:
  - skills
  - .claude-plugin/plugin.json
  - xt
  - t
---

<!-- ABOUTME: How work gets done on crochet — validating changes, branching, adding a skill. -->
<!-- ABOUTME: Describes the DevEx tooling, not the rules that tooling enforces. -->

# Development Workflow

This describes the tooling, the way the architecture doc describes the
codebase. It names the checks; it does not restate the rules they enforce,
because the checks are the truth and prose about them can only drift.

## Setup

Clone the repository and put [git-zhi](https://github.com/perigrin/git-zhi) on
`$PATH`. There is nothing to compile: crochet is markdown, and the files in the
tree are the files that ship.

## Validating a change

Crochet has no compiler to catch a mistake, so validation is these, in
order, cheapest first:

1. **Read the skill for internal consistency.** Do its steps reference `git zhi`
   subcommands that exist? Does a claim it makes about another skill still hold?
2. **Behavioural walkthrough against the live binary.** Run the commands the
   skill tells an agent to run, in a scratch repository, and observe what
   actually happens. This is the step that catches version skew: a skill can be
   internally consistent and still describe a flag the installed binary does not
   have, or an input mode it no longer accepts.
3. **Run the product checks.**

   ```bash
   sh t/git-zhi-subcommands.sh
   sh t/execute-selection-walkthrough.sh
   ```

   The first: every `git zhi` subcommand named in a fenced block or backtick
   span under `skills/` must really exist. This is the check that catches
   version skew at the level it actually happens: a subcommand's `--help` exits
   0 long after the flags beneath it have moved, and a companion invoked by
   hyphenated name stopped dispatching in v0.5.0 while the stale symlink kept
   answering.

   The second drives git-zhi in a throwaway scratch repository, playing an
   orchestrator and workers that follow the selection protocol in
   `skills/execute/SKILL.md` — the orchestrator assigns each pick, the worker
   confirms it with `next`, starts it and checks ownership. It prints one
   `ok`/`not ok` line per property, naming the scratch issues it judged, and
   exits non-zero on any `not ok`. It prints a `1..20` plan first and fails
   when a run judges fewer properties than that, so a deleted case fails the
   run rather than going quiet. It refuses to run below the
   `git_zhi_min_version` in `.claude-plugin/plugin.json`, because the protocol
   leans on behaviour observed at that version. Besides the selection cases it
   drives the refusal cases: a start refused for a `wip_limit` slot held from
   outside the run, a lost start, a failed ownership read, a human assignment
   made mid-run, self-resume, and a reused token. It takes a minute or two,
   since every start waits out the ownership check's settle interval, and set
   `WALKTHROUGH_KEEP` to a directory to keep its scratch chain for inspection.

   `sh t/execute-selection-walkthrough.sh control` runs the same setup and
   cases with R1 to R3 removed: bare, unassigned `next`, no ownership check and
   no give-back. Its verdict is inverted. It exits 0 only when that
   protocol-less run shows positive evidence of one of #26's real symptoms — a
   worker's recorded start on an issue of another milestone, or one issue that
   two workers' records both say they worked — **and** the setup precondition
   `ok - other milestone leads critical_chain` passed. A run where nothing
   started or nothing was worked has shown no symptom, so it exits non-zero.
   So exit 0 means the walkthrough can tell the protocol from its absence; a
   broken binary or a broken setup exits non-zero rather than passing as that
   absence.

   On 0.7.2 a `git zhi` read running while another worker writes could fail
   with `ref file is empty`, or with `no issue found matching` for an issue
   that exists (a sibling of perigrin/git-zhi#35). 0.8.0 retries a single
   lookup that lands mid-rewrite for up to about a second, so the second is rare
   rather than gone. A listing that meets
   an emptied ref file can still fail with the first; that is read from go-git
   v5.16.0's source, and no 0.8.0 walkthrough has shown it yet. Where it happens
   it shows as a `# stand-downs:` line quoting that text. The protocol absorbs it:
   the worker stands down, the orchestrator gives the assignment back and
   re-dispatches, and the issue is worked by a later worker — so progress is
   judged per issue, and such a run still passes.

   `xt/run.sh` runs only the first. The walkthrough is not wired into it: its
   cost would be paid on every project check, and its subject is a skill's
   protocol rather than the repository's consistency.

4. **Run the project checks.**

   ```bash
   sh xt/run.sh
   ```

   These ask whether the repo does what this document claims of it. `xt/run.sh`
   runs ten check families and its own ABOUTME carries the count and the arithmetic; among them
   are the first product check above, `git zhi docs check`, no live document declaring
   a `covers:` list and naming nothing, symmetric links between decisions, and
   the backstop over accepted decisions that no live document cites. **That list
   is not exhaustive**, and naming it here in full would be a second place to
   keep one count true. Read the banners in `xt/run.sh` for the whole set.

   It ends by running itself against `xt/fixture`, which is broken on purpose
   — a runner that can no longer fail has failed open, and you would stop
   watching for what it caught.

5. **Check the documentation structure directly** when you want the detail.

   ```bash
   git zhi docs check     # reachability, dead links, decision numbering, covers paths
   git zhi docs health    # drift between a doc's covers: paths and their churn
   ```

   Read `docs health` carefully: its summary reports three zeros both when
   nothing has drifted and when it is observing no documents at all.

6. **Let the review gate read the live documents against the diff.** Nothing
   above does. Every check here asks whether the repository is internally
   consistent; none asks whether a document still says something true after the
   branch changed what it describes.

   `crochet:review` does, as a judgment rather than a check — its coverage lens
   reads each live document whose `covers:` paths the diff touches, plus
   `CLAUDE.md` on every diff. A finding is the diff falsifying a claim a document
   makes, or completing work a document describes as pending. Most branches
   produce nothing, which is the expected outcome and worth recording when it
   happens.

   This is last because the judgment in it cannot be automated. Steps 3 to 5 run;
   steps 1 and 2 are read and walked by a person or an agent, the same as this
   one, and this step differs from them in what it reads rather than in who
   performs it.

### Writing a check that can be trusted

Two rules, both learned by getting them wrong more than once:

**Write one check that passes today for every check that fails today.** A suite
that only knows how to fail cannot detect its own absence. If every assertion is
of the form "this should error", then a harness that never ran, a binary that is
missing, and a genuine defect are indistinguishable — they all produce a
non-zero exit. Pair every red assertion with one that must be green, so a
silently broken harness shows up as the green one failing.

**Read the failure text, not the exit code.** A check that exits non-zero for
the wrong reason has told you nothing. `127` from a missing file and the
specific error you were expecting both satisfy `! command`. Where the logic is
subtle, revert the fix and confirm the test goes red for the reason you
intended — that proves the test can fail, rather than assuming it.

Both exist because the same defect appeared four times in one day, in four
different tools, including in the checks written to catch it.

Observation beats inference throughout. Where a skill asserts how the CLI
behaves, that assertion should have been produced by running the command, not
by reading another document that says so.

## Branching

Feature branches come off `pu` and return to it by pull request. `pu` is
protected: never push to it directly, and never merge or force-push it.

## Adding a skill

1. Create `skills/<name>/SKILL.md` with `name` and `description` frontmatter.
   If the skill is internal, add `user-invocable: false` and say so in its text.
2. Add a row to the README's skills table, or to its internal-skills line.
3. Update the description in `.claude-plugin/plugin.json` if the skill changes
   what the plugin is for.

`xt/run.sh` checks that every directory under `skills/` has a `SKILL.md`, and
checks the README against the skills in both directions, so a skill added to
one and not the other is caught rather than noticed.

## Releasing

**Publishing crochet is two repositories.** The plugin's own version lives in
`.claude-plugin/plugin.json`; the marketplace advertises a version of its own in
`perigrin/claude-plugins-marketplace`. Merging here changes what the repository
holds. It does not change what a fresh `/plugin install crochet` resolves to —
that is the marketplace's copy, and it is a separate pull request in a separate
repository.

Nothing enforces that the two agree. `claude plugin tag` validates it when run,
and is the only thing that does.

1. **Bump `version` in `.claude-plugin/plugin.json`.** Minor for a user-visible
   behaviour change — a default that flips, a flag that changes meaning. Patch
   for corrections that leave behaviour alone.
2. **Raise `git_zhi_min_version` if any skill now depends on git-zhi behaviour
   that did not exist below it.** This is the part with teeth: `crochet:preflight`
   compares the installed binary against it, so leaving it low lets preflight
   report a healthy environment to an agent whose skills cannot work in it.
3. **Open a pull request against `pu` and merge it.**
4. **Bump the same version in the marketplace repository's
   `.claude-plugin/marketplace.json`**, as its own pull request. Until this
   merges, a fresh install gets the previous release.
5. **Update locally and confirm what you got:**

   ```bash
   claude plugin marketplace update perigrin-marketplace
   claude plugin update crochet
   ```

   Then restart, and check that the installed copy carries the change you just
   shipped rather than trusting the version number. A cached plugin is a third
   place the version is recorded, and an agent editing skill files in a checkout
   while running skills from an older cache is not writing the thing it is
   running.

## Changing a live document

Update the document first, then build to match, in one pull request. The
document is briefly false on the branch; that is the red state, not a defect.
The reasoning is recorded in `docs/decisions/0001-documentation-architecture.md`.
