# Analyze Code Impact

A [Cursor AI Skill](https://cursor.com/docs/skills) that analyzes code change impact by running `git diff` against a base branch and generating a structured risk assessment report with dependency tracking.

## What It Does

When you ask "analyze the impact of my changes" or "what's affected by my code changes", this skill will:

1. **Diff your branch** against a base branch (default: `origin/develop`)
2. **Categorize changed files** by type (component, utility, config, style, test, etc.)
3. **Track shared resource impact** — exhaustively search for all usage sites of any modified public component, hook, utility, or API
4. **Assess risk levels** — assign High / Medium / Low risk based on the scope of impact
5. **Generate a structured Markdown report** with dependency graphs and actionable recommendations

## Example Output

```
# Code Impact Analysis Report

**Branch**: `feature/user-auth` → `origin/develop`
**Changed files**: 12
**Analysis date**: 2026-03-11

## Risk Assessment

| Risk Level | File | Reason |
|------------|------|--------|
| 🔴 High   | src/utils/auth.ts | Used by 23 files across 4 modules |
| 🟡 Medium | src/components/Header.tsx | Shared layout component |
| 🟢 Low    | src/pages/settings.tsx | Isolated page component |

...
```

## Installation

Ask your AI agent to install it directly:

> Install the analyze-code-impact skill from https://github.com/zhangyiabc/analyze-code-impact

or Copy the skill directly into your project:

```bash
git clone https://github.com/zhangyiabc/analyze-code-impact.git /tmp/analyze-code-impact
cp -r /tmp/analyze-code-impact/skills/analyze-code-impact .cursor/skills/
```

## Usage

Once installed, simply ask Cursor Agent in natural language:

- "分析一下我的代码改动影响" / "Analyze the impact of my changes"
- "对比 origin/main 看看改了什么，影响范围多大"
- "Review my code changes against develop"
- "What files are affected by my changes?"
- "帮我做一下 diff 分析"

The skill auto-activates when it detects keywords like **impact analysis**, **change impact**, **affected files**, **code review**, or **diff analysis**.

### Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| Base branch | `origin/develop` | The branch to compare against. Specify with "compared to", "against", "对比", "相对于" followed by a branch name. |
| Workspace path | Auto-detected | The git repo root (directory containing `.git`). |

### Example Commands

```
# Use default base branch (origin/develop)
分析代码影响

# Specify a different base branch
Analyze impact against origin/main

# Chinese with specific branch
对比 origin/release/v2.0 分析影响范围
```

## Report Sections

The generated report includes:

| Section | Description |
|---------|-------------|
| **Summary** | One-paragraph overview of changes and overall impact |
| **Risk Assessment** | Table of all changed files with risk levels and reasons |
| **Changed Files by Category** | Files grouped by type (Components, Utilities, Config, etc.) |
| **Public/Shared Resource Impact** | Detailed analysis of shared resources with all consumer files |
| **Dependency Graph** | Text-based visualization of key dependency relationships |
| **Recommendations** | Testing focus areas, potential issues, and improvement suggestions |

## Skill Structure

```
skills/analyze-code-impact/
└── SKILL.md          # Core instructions for the agent
```

## How It Works

The skill instructs the Cursor Agent to:

1. Run `git diff <baseBranch> --name-only` to get changed files
2. Run `git diff <baseBranch> -- "<file>"` for each file to get detailed diffs
3. Use **Grep** and **SemanticSearch** to find all consumers of modified shared resources
4. Synthesize findings into a structured Markdown report

Key design principles:

- **Public resources are top priority** — modifications to shared code get exhaustive dependency analysis
- **Specificity over generalization** — reports include actual file paths, function names, and line references
- **Risk over volume** — a small change to a widely-used utility is rated higher risk than a large change to an isolated component
- **Verified dependencies** — actual usage is confirmed via code search, not guessed from file names

## Requirements

- [Cursor](https://cursor.com) 2.4+ (for native skill support)
- A git repository with a remote base branch to diff against

## Contributing

Contributions are welcome! Feel free to:

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -m "Add improvement"`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

## License

This project is licensed under the [MIT License](LICENSE).
