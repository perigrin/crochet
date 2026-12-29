---
name: how-to-use-git-zhi
description: Agent-facing git-zhi command reference. Consult it before you run any `git zhi` command, especially a write that takes stdin. It maps intents to commands, input modes and output.
user-invocable: false
---
<!-- ABOUTME: Internal agent-facing reference that maps intents to git zhi commands, input modes and output. -->
<!-- ABOUTME: Agents consult it before they run git zhi commands; it is not user-invocable (user-invocable: false). -->

# crochet:how-to-use-git-zhi

**Internal skill.** This skill is an agent-facing command reference for
day-to-day git-zhi operation. Other skills consult it by name. It sets
`user-invocable: false`, so it has no user-facing slash command. It does not
cover adoption (`crochet:onboard`) or binary setup (`crochet:install`). It
assumes that git-zhi is installed and that a chain exists.

## Prerequisites

Before you continue, run `which git-zhi` to make sure that `git-zhi` is available.
If it is not found, run `crochet:install` to install it.

## The stdin convention

Give titles and short metadata as positional args or flag values. Give body
content through a stdin pipe. **`issue add` reads stdin only as a whole issue
spec: the title goes in YAML frontmatter, not in a positional argument.** If you
give the title as a positional argument, `issue add` uses a different code path.
That code path does not read stdin at all.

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

`issue add "Title" --body -` reads stdin from 0.7.2, and it refuses an empty
pipe rather than create an issue with no body (observed again on 0.8.0).
`git_zhi_min_version` requires 0.8.0, so both behaviours hold in every supported
environment.

**The habit it earned is worth more than the fix.** Through 0.7.1, git-zhi
stored the `-` as the literal body, one character long. The command exited 0
and printed `Created <id>: <title>`: it never read the writing end of the pipe.
The issue then had no acceptance criteria. So `verify` found nothing to run for
it, and `issue edit --state done` closed it without the
`N/N acceptance criteria verified` line.

**An absent line was the only tell.** Three issues were created and two closed
green before anyone noticed. So after any write that should have stored content, check
that the content is there rather than that the command succeeded.

## State model: verbs vs nouns

`git zhi issue edit <ref> --state` takes a transition **verb**:
`start`, `pause`, `resume`, `done`, `cancel`, `reopen`.
`git zhi status` / `git zhi list --format json` **report** a state **noun**.
The two vocabularies are different. An agent that reads a noun must map it back
to the verb.

| Reported noun | Reached by | Advanced by |
|---|---|---|
| `pending` | (initial state on `issue add`) | `start` → `in-progress` |
| `in-progress` | `start` (also where `pause`/`resume` land — no distinct `paused` noun) | `done` → `done` |
| `done` | `done` | `reopen` → `reopened` |
| `reopened` | `reopen`, and only from `done` | `start` → `in-progress` |

Note: the reported noun is `in-progress` with a **hyphen**, not `in_progress`.

Note: the `--state` flag's own `--help` string lists only `start, pause, resume, done, cancel`.
It omits `reopen`, which the state machine accepts. This is the one place where
the "`--help` wins" rule below is known to be wrong. It is important because
`crochet:execute` depends on `reopen` for its PAAD review cycle. This was
observed on the installed binary, not read from the help text.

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
hex digits**. These results were measured on 0.8.0, for `01a2a272-a72e-708b-b792-04917efacd8f`:

```
git zhi issue show 01a2a272-a72e      # resolves (prefix)
git zhi issue show 7efacd8f           # resolves (the short id list and show print)
git zhi issue show 04917efacd8f       # resolves (a longer suffix)
git zhi issue show a72e               # resolve ref: no issue found matching "a72e"
git zhi issue show facd8f             # no issue found: a suffix needs eight digits
```

**The eight characters that `list` and `show` print are the last eight of the
uuid.** These characters are random, so issues created together get different
ones, and each one resolves. Below 0.8.0, the commands printed the first eight
characters. These were a timestamp that the issues from one refinement run
shared, so the short id on screen matched all of them (perigrin/git-zhi#37).

**An inner segment is never a ref.** It is neither a prefix nor an eight-digit
suffix, so it fails loudly the first time anyone tries it.

So the short id is a *handle* within one chain. But it is still a *label* in
anything that outlives the chain, such as an issue body, a commit message or a
postmortem. The reason is that a chain rebuilt elsewhere, or a later issue, can
share eight digits, and git-zhi refuses an ambiguous ref rather than guess. In
those places, write the full id. Take it from `--format json`, not from the column.

Note the asymmetry from the stdin section: `issue add` is `arg + flag` (no stdin),
and `issue edit --body -`/`--batch`/`--split` are `stdin`. The dash is not
optional, and the asymmetry is the point. `--body` is a string flag whose value
names where the body comes from. By contrast, `--batch` and `--split` are
booleans that read stdin by definition. The binary rejects a bare `--body`; it
does not read the body from stdin.

## Worker identity: `ZHI_ACTOR`

Every transition records who made it. To declare itself, a worker sets
`ZHI_ACTOR` on each `git zhi` command:

```bash
ZHI_ACTOR=agent:<token> git zhi next
ZHI_ACTOR=agent:<token> git zhi issue edit <ref> --state start
```

In an agent harness, each shell command is its own process, so an `export` does
not survive to the next invocation. When the worker sets the same token on every
command, that is one declaration for the worker, not many. The read side and the
write side resolve the same actor.

The actor resolves in this order: an explicit `--actor` flag where a command has
one, then `ZHI_ACTOR`, then a value derived from git's `user.name` and `user.email`.

**Only `next` and `project next` take `--actor`, and both are read-side.** No
write command has the flag (git-zhi ADR 0004). So on the write path, `ZHI_ACTOR`
is the only way to declare an identity. Use bare `git zhi next` with `ZHI_ACTOR`
set on the command. Do not use `next --actor`. A worker that passes the flag on
the read side, while the write side reads the environment, gets two identities.

The value must name its type: `agent:` or `human:`. git-zhi refuses a bare
string at this boundary and does not apply a default. A default would silently
record agents as humans. A human declares the same way:

```bash
ZHI_ACTOR=human:chris git zhi issue edit <ref> --state done
```

With no `ZHI_ACTOR` set, the behaviour is exactly what it was before this
feature existed: the git-author derivation, one actor, and no migration.

**Why this matters.** Every agent in one repository shares the git author
config. So without a declared identity, all the agents resolve to the same
actor. Then `next` gives each of them whatever another agent started, and the
exclusion that keeps two workers off one issue excludes nothing. Identity is for
coordination, never authorization. A declared value is unverified, and it is not
a basis to decide what a worker may do.

This requires git-zhi 0.6.0, and `git_zhi_min_version` is above that version.
`crochet:preflight` reports the installed version against that floor and warns.
It does not block, so an older binary runs anyway.

## JSON output (field inventory)

Pass `--format json` (a global flag) to get machine-readable output. For the
commands that an agent parses, these are the keys that it relies on:

- **`git zhi status`** — `head`, `title`, `state`, `milestone`, `ready_count`. When no chain exists, the output has a `message` field with `ready_count` instead of the chain keys. The **Pipeline Orientation** section of `crochet:preflight` shows how these keys map to pipeline position. Run `git zhi status --format json` for the live shape.
- **`git zhi list`** — `{ "issues": [ … ] }`, an **object that wraps an array**. Each issue carries `id`, `title`, `state`, `urgency`, `milestone`, `labels`, `created`, `updated`, `body`. Run `git zhi list --format json` for the live shape.
- **`git zhi issue list`** — a **bare array**, `[ … ]`, with the same per-issue keys. The two commands differ at the top level, and only there. Code written for one silently returns nothing when you point it at the other. `crochet:preflight` runs `issue list --all`, so an orientation step that parses `.issues[]` gets an empty result. That step then reports no chain for a live one.
- **`git zhi next`** — the same per-issue keys as a `list` issue, plus a `description` key (it resolves the HEAD issue). It gives an error when the chain is empty.
- **`git zhi issue show <ref>`** — the same per-issue keys as `next` (the `list` issue keys plus `description`).

To see the live shape of any of these, run `git zhi <cmd> --format json`.

## When this reference and the CLI disagree

Confirm the current surface with `git zhi <cmd> --help`. This reference is
verified against git-zhi 0.7.2. The passages marked 0.8.0 were observed again on
that version. The CLI changes over time. **When `--help` and this reference
disagree, `--help` wins.** Use the current surface that `--help` shows, and do
not treat this reference as authoritative for that command.

git-zhi marks unfinished surfaces inline in its own `--help` output (for example,
"not yet implemented"). So to know whether a specific flag works, trust `--help`.
For example, `git zhi list --graph` still carries the marker on 0.8.0. Treat
that as an illustration of the pattern, not as a maintained list. Always confirm
with `--help`.

This reference previously named `issue add --after` and `--before` alongside it.
Both have been implemented since 0.5.0. The stale claim outlived the fact by four
releases, in a file whose own rule is that `--help` wins.

**`--help` can also be wrong, and one case is on record.** Through 0.6.0,
`git zhi list --help` advertised `--all  include done and cancelled issues`. But
the flag was accepted, exited 0 and changed nothing: the output with it was
byte-identical to the output without it. It was fixed in 0.7.0, and both forms
now return every issue. The habit it earned outlives it. Where the effect of a
flag matters, check that the output changed rather than that the command succeeded.

## Companion subcommands

These companion subcommands exist: `historian`, `jira`, `sanbao`, `docs`, `mermaid`, `project`. Run `git zhi <name> --help` for their surface.
