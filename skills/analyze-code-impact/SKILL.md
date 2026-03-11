---
name: analyze-code-impact
description: >-
  Analyze code change impact by running git diff against a base branch and
  generating a structured risk assessment report with dependency tracking.
  Use when the user asks to analyze code impact, review code changes, check
  what's affected by their changes, or mentions "impact analysis",
  "change impact", "affected files", "code review", "diff analysis".
license: MIT
metadata:
  author: zhangcheng
  version: "1.0.0"
---

# Code Impact Analysis

Analyze the impact of code changes on the current branch relative to a base branch, producing a structured Markdown report.

## Workflow

### Step 1: Determine parameters

Identify from the user's message or context:

- **Base branch**: Default `origin/develop`. Look for keywords like "相对于", "对比", "compared to", "against", "based on" followed by a branch name.
- **Workspace path**: The git repo root. Use the workspace path from context (the directory containing `.git`).

### Step 2: Get changed files

Run in the workspace root:

```bash
git diff <baseBranch> --name-only
```

If this fails with "bad revision", the base branch may not exist. Try `origin/main` or `main` as fallback, or ask the user.

### Step 3: Get diff content

For each changed file, run:

```bash
git diff <baseBranch> -- "<filePath>"
```

Collect all diffs. If a file diff fails, skip it and note it in the report.

### Step 4: Analyze and generate report

Using the diff content, produce a structured analysis report following the template below. Focus on:

1. **Categorize changes** — group files by type (component, utility, config, style, test, etc.)
2. **Identify public/shared resource changes** — flag modifications to shared components, utility functions, hooks, or APIs that are used across multiple files. Use Grep to find all usage sites of any modified public resource.
3. **Assess impact scope** — for each changed file, identify which other parts of the codebase depend on it
4. **Evaluate risk level** — assign risk levels (High / Medium / Low) based on the scope of impact
5. **Provide recommendations** — suggest testing focus areas and potential issues to watch for

### Step 5: Present the report

Output the report in the format described below.

## Report Template

```markdown
# Code Impact Analysis Report

**Branch**: `<current branch>` → `<base branch>`
**Changed files**: <count>
**Analysis date**: <date>

## Summary

<One-paragraph overview of the changes and their overall impact>

## Risk Assessment

| Risk Level | File | Reason |
|------------|------|--------|
| 🔴 High   | ... | ... |
| 🟡 Medium | ... | ... |
| 🟢 Low    | ... | ... |

## Changed Files by Category

### <Category Name> (e.g., Components, Utilities, Config)

- `path/to/file` — <brief description of change>

## Public/Shared Resource Impact

<For each modified shared resource>

### `<resource name>` (path/to/file)

**Change**: <what was modified>
**Used by**:
- `path/to/consumer1` — <impact assessment>
- `path/to/consumer2` — <impact assessment>

## Dependency Graph

<Text-based visualization of key dependency relationships affected>

## Recommendations

### Testing Focus
- <specific areas that need testing>

### Potential Issues
- <things to watch out for>

### Suggested Improvements
- <optional optimization or refactoring suggestions>
```

## Key Principles

- **Public resources are top priority**: When a shared component, hook, utility, or API is modified, exhaustively search for all usage sites using Grep before assessing impact.
- **Be specific**: Include actual file paths, function names, and line references. Don't generalize.
- **Risk over volume**: A small change to a widely-used utility is higher risk than a large change to an isolated component.
- **Verify dependencies**: Use Grep/SemanticSearch to confirm actual usage, don't guess from file names alone.
