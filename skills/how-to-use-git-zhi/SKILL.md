---
name: how-to-use-git-zhi
description: Agent-facing git-zhi command reference — consult before running any `git zhi` command, especially writes that take stdin. Maps intents to commands, input modes, and output.
user-invocable: false
---
<!-- ABOUTME: Internal agent-facing reference mapping intents to git zhi commands, input modes, and output. -->
<!-- ABOUTME: Consulted before running git zhi commands; not user-invocable (user-invocable: false). -->

# crochet:how-to-use-git-zhi

**Internal skill.** An agent-facing command reference for day-to-day git-zhi
operation. Consulted by name; `user-invocable: false`, so no user-facing slash command.
It does not cover adoption (`crochet:onboard`) or binary setup (`crochet:install`)
— it assumes git-zhi is installed and a chain exists.

## Prerequisites

Before proceeding, verify that `git-zhi` is available by running `which git-zhi`.
If not found, run `crochet:install` to set it up.

## The stdin convention

Titles and short metadata are positional args or flag values. Body content
arrives via a stdin pipe. **`issue add` reads stdin only as a whole issue
spec — the title in YAML frontmatter, no positional argument.** Passing the
title positionally puts `issue add` on a different code path that does not read
stdin at all.

```bash
# RIGHT: a whole spec on stdin. The title is in the frontmatter, not an argument.
printf -- '---\ntitle: "Fix login"\n---\n\nLong body text...\n' |
    git zhi issue add --milestone <m>

# RIGHT: a short body as a flag value, title positional.
git zhi issue add "Fix login" --body "Short body text"

# WRONG: a positional title with a body on stdin. Errors, title is required.
echo "Long body text..." | git zhi issue add "Fix login"

# stdin IS the input mode for issue edit body replacement:
echo "New body text..." | git zhi issue edit <ref> --body -
```

`issue add "Title" --body -` reads stdin from 0.7.2, and an empty pipe is
refused rather than creating a bodyless issue (observed again on 0.8.0).
`git_zhi_min_version` requires 0.8.0, so both hold in every supported
environment.

**The habit it earned is worth more than the fix.** Through 0.7.1 the `-` was
stored as the literal body, one character long, while the command exited 0
printing `Created <id>: <title>`: the writing end of the pipe was simply never
read. The issue then had no acceptance criteria, so `verify` found nothing to
run for it and `issue edit --state done` closed it without the
`N/N acceptance criteria verified` line. **An absent line was the only tell** —
three issues were created and two closed green before anyone noticed. So after
any write that should have stored content, check that the content is there
rather than that the command succeeded.

## State model: verbs vs nouns

`git zhi issue edit <ref> --state` takes a transition **verb**:
`start`, `pause`, `resume`, `done`, `cancel`, `reopen`.
`git zhi status` / `git zhi list --format json` **report** a state **noun**.
The two vocabularies are different — an agent reading a noun must map back to the verb.

| Reported noun | Reached by | Advanced by |
|---|---|---|
| `pending` | (initial state on `issue add`) | `start` → `in-progress` |
| `in-progress` | `start` (also where `pause`/`resume` land — no distinct `paused` noun) | `done` → `done` |
| `done` | `done` | `reopen` → `reopened` |
| `reopened` | `reopen`, and only from `done` | `start` → `in-progress` |

Note: the reported noun is `in-progress` with a **hyphen**, not `in_progress`.

Note: the `--state` flag's own `--help` string lists only `start, pause, resume, done, cancel` — it omits `reopen`, which the state machine accepts. This is the one place the "`--help` wins" rule below is known to be wrong, and it matters because `crochet:execute` depends on `reopen` for its PAAD review cycle. Observed on the installed binary rather than read from the help text.

## Intent → command

| Intent | Command | Input mode | Output |
|---|---|---|---|
| Find next work | `git zhi next [--label <l>]` — bare, with `ZHI_ACTOR` set | env | this worker's assignment, which the orchestrator made before dispatch |
| Find next work across repos | `git zhi project next <file.yaml>` — needs an identity | env or flag | cross-repo recommendation |
| Inspect the chain | `git zhi list [--ready] [--milestone <m>] [--label <l>] [--critical]` | flag | open issues |
| Inspect the chain, including done | `git zhi issue list --all` | flag | every issue |
| View an issue | `git zhi issue show [<ref>]` | arg | issue detail |
| Check work state | `git zhi status` | none | HEAD + ready_count |
| Create an issue | `git zhi issue add "<title>" --body "<text>" [--milestone <m>]` | arg + flag | new issue (JSON array) |
| Transition / edit an issue | `git zhi issue edit <ref> --state <verb> [--assign <id>] [--label <l>] …` | arg + flag | updated issue |
| Replace an issue body | `git zhi issue edit <ref> --body -` | stdin | updated issue |
| Bulk edits | `git zhi issue edit <ref> --batch` | stdin (JSON ops) | results |
| Split an issue | `git zhi issue edit <ref> --split` | stdin | new issues |
| Manage milestones | `git zhi milestone add|edit|list|show <name>` | arg + flag | milestone(s) |

Input mode is one of `arg` (positional), `flag`, `stdin` (piped), or `none`.

### What `<ref>` is, and why the id you can see is often not one

A `<ref>` is a **prefix** of the issue's uuid, or a **suffix of at least eight
hex digits**. Measured on 0.8.0, for `01a2a272-a72e-708b-b792-04917efacd8f`:

```
git zhi issue show 01a2a272-a72e      # resolves (prefix)
git zhi issue show 7efacd8f           # resolves (the short id list and show print)
git zhi issue show 04917efacd8f       # resolves (a longer suffix)
git zhi issue show a72e               # resolve ref: no issue found matching "a72e"
git zhi issue show facd8f             # no issue found: a suffix needs eight digits
```

**The eight characters `list` and `show` print are the uuid's last eight**, which
are random, so issues created together get different ones and each resolves.
Below 0.8.0 they printed the first eight, a timestamp that issues from one
refinement run shared, so the short id on screen matched all of them
(perigrin/git-zhi#37).

**An inner segment is never a ref.** Neither a prefix nor an eight-digit suffix,
it fails loudly the first time anyone tries it.

So the short id is a *handle* within one chain but still a *label* in anything
that outlives it — an issue body, a commit message, a postmortem — because a
chain rebuilt elsewhere or a later issue can share eight digits, and an
ambiguous ref is refused rather than guessed. Write the full id there, taken
from `--format json`, not from the column.

Note the asymmetry from the stdin section: `issue add` is `arg + flag` (no stdin);
`issue edit --body -`/`--batch`/`--split` are `stdin`. The dash is not optional
and the asymmetry is the point: `--body` is a string flag whose value names
where the body comes from, where `--batch` and `--split` are booleans that read
stdin by definition. A bare `--body` is rejected by the binary, not read from
stdin.

## Worker identity: `ZHI_ACTOR`

Every transition records who made it. A worker declares itself by setting
`ZHI_ACTOR` on each `git zhi` command:

```bash
ZHI_ACTOR=agent:<token> git zhi next
ZHI_ACTOR=agent:<token> git zhi issue edit <ref> --state start
```

In an agent harness each shell command is its own process, so an `export` does
not survive to the next invocation. Setting the same token on every command is
one declaration for the worker, not many: the read side and the write side
resolve the same actor.

The actor resolves in order: an explicit `--actor` flag where a command has one,
then `ZHI_ACTOR`, then a derivation from git's `user.name` and `user.email`.

**Only `next` and `project next` take `--actor`, and both are read-side.** No
write command has the flag (git-zhi ADR 0004), so on the write path `ZHI_ACTOR`
is the only way to declare an identity. Use bare `git zhi next` with
`ZHI_ACTOR` set on the command rather than `next --actor`: passing it on the read side while
the write side reads the environment is how one worker ends up with two
identities.

The value must name its type — `agent:` or `human:`. A bare string is refused
at this boundary rather than defaulted, because defaulting would silently record
agents as humans. A human declares the same way:

```bash
ZHI_ACTOR=human:chris git zhi issue edit <ref> --state done
```

With no `ZHI_ACTOR` set, behaviour is exactly what it was before this existed:
the git-author derivation, one actor, no migration.

**Why this matters.** Every agent in one repository shares the git author
config, so without a declared identity they all resolve to the same actor —
`next` hands each of them whatever another started, and the exclusion that
keeps two workers off one issue excludes nothing. Identity is for coordination,
never authorization: a declared value is unverified and is not a basis for
deciding what a worker may do.

Requires git-zhi 0.6.0, which `git_zhi_min_version` is above.
`crochet:preflight` reports the installed version against that floor and warns;
it does not block, so an older binary runs anyway.

## JSON output (field inventory)

Pass `--format json` (a global flag) to get machine-readable output. For commands
an agent parses, the keys it relies on:

- **`git zhi status`** — `head`, `title`, `state`, `milestone`, `ready_count` (and a `message` field with `ready_count` instead of the chain keys when no chain exists). `crochet:preflight`'s **Pipeline Orientation** section shows how these keys map to pipeline position; run `git zhi status --format json` for the live shape.
- **`git zhi list`** — `{ "issues": [ … ] }`, an **object wrapping an array**; each issue carries `id`, `title`, `state`, `urgency`, `milestone`, `labels`, `created`, `updated`, `body`. Run `git zhi list --format json` for the live shape.
- **`git zhi issue list`** — a **bare array**, `[ … ]`, with the same per-issue keys. The two differ at the top level and only here: code written for one returns nothing when pointed at the other, silently. `crochet:preflight` runs `issue list --all`, so an orientation step that parses `.issues[]` gets an empty result and reports no chain for a live one.
- **`git zhi next`** — the same per-issue keys as a `list` issue plus a `description` key (it resolves the HEAD issue). Errors when the chain is empty.
- **`git zhi issue show <ref>`** — the same per-issue keys as `next` (the `list` issue keys plus `description`).

To see the live shape of any of these, run `git zhi <cmd> --format json`.

## When this reference and the CLI disagree

Confirm the current surface with `git zhi <cmd> --help`. This reference is
verified against git-zhi 0.7.2, with the passages marked 0.8.0 observed
again there, and the CLI evolves. **When `--help` and this
reference disagree, `--help` wins** — proceed using `--help`'s current surface
and do not treat this reference as authoritative for that command.

git-zhi marks unfinished surfaces inline in its own `--help` output (e.g.
"not yet implemented"), so for whether a specific flag works, trust `--help`.
For example, `git zhi list --graph` still carries the marker on 0.7.1 — but
treat that as an illustration of the pattern, not a maintained list; always
confirm with `--help`. This reference previously named `issue add --after` and
`--before` alongside it; both have been implemented since 0.5.0, and the stale
claim outlived the fact by four releases in a file whose own rule is that
`--help` wins.

**`--help` can also be wrong, and one case is on record.** Through 0.6.0,
`git zhi list --help` advertised `--all  include done and cancelled issues`
while the flag was accepted, exited 0 and changed nothing — output with it was
byte-identical to output without. It was fixed in 0.7.0 and both forms now
return every issue. The habit it earned outlives it: where a flag's effect
matters, check that the output changed rather than that the command succeeded.

## Companion subcommands

Companion subcommands — `historian`, `jira`, `sanbao`, `docs`, `mermaid`, `project` — exist; run `git zhi <name> --help` for their surface.
