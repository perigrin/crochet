---
name: report
description: Generate narrative reports from user-defined templates. Collect data through git zhi CLI commands and write the report with embedded Mermaid charts
---

<!-- ABOUTME: Renders a narrative report from a user template with data from git zhi commands. -->
<!-- ABOUTME: Templates live in docs/reports/ or ~/.config/zhi/reports/; crochet:verify checks them. -->

## Prerequisites

Before you continue, run `which git-zhi` to verify that `git-zhi` is available. If it is not found, run `crochet:install` to install it.

# crochet:report

This skill reads a user-defined report template and executes the data collection commands that the template declares. It then writes a narrative report with embedded Mermaid charts.

## Trigger

The user invokes `crochet:report <template-name>` or `crochet:report <template-name> --milestone <name>`.

## Template Discovery

Search these locations in order:
1. `docs/reports/<name>.md` in the current repo
2. `~/.config/zhi/reports/<name>.md` for personal templates
3. If the template is not found, list the available templates and ask

## Template Format

```yaml
---
name: recurring-status
data:
  - git zhi project show projects/auth-overhaul.yaml --format json
  - git zhi sanbao HEAD --format json
  - git zhi verify HEAD --format json
  - git zhi docs health --format json
schedule: recurring
---

## Prompt

Produce a team status report. Professional tone, direct. Lead with
what shipped, then risks, then forecast. Embed a Gantt chart and a
DAG chart. Keep under 500 words.

## Structure

### Summary
### What Shipped
### Risks & Blockers
### Forecast
### Quality Health
### Charts
```

## Process

1. **Find the template** by name in the discovery paths.
2. **Parse the frontmatter** for `data:` commands and `schedule:` metadata.
3. **Execute each data command** in the shell. Collect the JSON output.
4. **Read the prompt section** for narrative guidance (tone, length, emphasis).
5. **Write the content.** Follow the structure sections exactly, in order.
6. **Embed Mermaid charts.** Pipe the JSON data through `git zhi mermaid gantt` and `git zhi mermaid dag`. Put the output in fenced code blocks.
7. **Output** the completed report to stdout or to a specified file.

## Key Constraints

- **Structure is authoritative.** Produce exactly the sections that `## Structure` lists, in that order. The prompt gives narrative guidance in the structure. It does not override or reorder sections.
- **Data commands are the only data source.** Do not fabricate metrics. If a command fails or returns no data, write that in the report. Do not guess.
- **Generate the charts. Do not draw them by hand.** Pipe JSON through `git zhi mermaid gantt|dag` for the chart content. Put it in ` ```mermaid ` fenced blocks.
- **If a data command requires a milestone and `--milestone` did not specify one,** use the most recently active milestone from `git zhi milestone list --format json`.
