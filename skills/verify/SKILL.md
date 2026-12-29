---
name: verify
description: Environment health check skill — checks four areas of the crochet environment and reports the findings
---
<!-- ABOUTME: A user invokes this skill to check report templates, plugins, data commands and template structure. -->
<!-- ABOUTME: It is different from preflight: verify is explicit and complete, preflight is lightweight and automatic. -->

# crochet:verify

This is a thorough, on-demand environment health check. Users who want to audit the crochet environment invoke it directly. Other crochet skills use `crochet:preflight` for their automatic lightweight startup check. This skill goes deeper.

## First Step

Run `crochet:preflight` as the first step. Preflight confirms that git-zhi is available and loads the capabilities map. If preflight fails, report the failure and stop. The remaining checks need git-zhi.

## Verification Areas

Verify runs four checks in order. It collects the findings for a final report.

### 1. Report Template Validity

Find the report templates where `crochet:report` finds them: `docs/reports/*.md` in the current repo, and `~/.config/zhi/reports/*.md` for personal templates. `crochet:report` defines the template format, so this check follows it. For each template file that you find:

- Parse the frontmatter. Confirm that the required keys are present (at minimum: `name`).
- Confirm that the template body is not empty.
- If a template does not parse or a required key is missing, report it as invalid.

If you find no templates, report that finding. It is not an error, but the user should know.

### 2. Plugin Commands on PATH

For each plugin in the capabilities manifest, identify the commands that the plugin needs. Check each command with `which <command>`. Report each command that is not on PATH.

Check these commands at a minimum:

- `git-zhi` — all crochet skills require it
- All other commands that installed plugin manifests declare

### 3. Data Command Execution

For each report template whose frontmatter has a `data:` list, run each command in the list. Capture the exit code and the output. Report each data command that exits non-zero or produces no output.

If a template has no `data:` list, skip it for this check.

### 4. Template Structural Completeness

Review the structure of each template for these conditions:

- The frontmatter defines each placeholder variable that the body references, or the data command will supply it.
- The template structure follows the expected layout (frontmatter block, body, optional Mermaid chart sections).
- The template has no unclosed template directives and no malformed Mermaid fence blocks.

Report each structural issue that you find.

## Output

After you run all four checks, produce a summary report:

```
crochet:verify — environment health check
==========================================
preflight:          OK
template validity:  <N> templates checked, <M> issues
PATH checks:        <N> commands checked, <M> missing
data commands:      <N> commands checked, <M> failures
template structure: <N> templates checked, <M> issues

<detail for each issue found>
```

If all checks pass with no issues, say this explicitly: "All checks passed."

## Key Constraints

- **Never modify the environment.** Verify is read-only. It reports findings. It does not fix them.
- **Report all findings.** Do not stop at the first failure. Complete all four checks. Report everything.
- **Distinguish warnings from errors.** Missing optional fields are warnings. Missing required fields and non-zero exits of data commands are errors.
