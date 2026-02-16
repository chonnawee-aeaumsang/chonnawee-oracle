# context-finder Agent

**Purpose**: Fast search through git history, retrospectives, issues, and codebase.

**Model**: haiku (fast, cost-effective)

## Usage

Use Task tool with `subagent_type='context-finder'`

## Modes

- **No args** → DEFAULT MODE: Tiered + scored output of recent context
- **With query** → SEARCH MODE: Search specific topic

## Search Locations

1. Git log (commits, messages)
2. ψ/memory/retrospectives/
3. ψ/memory/learnings/
4. GitHub issues (via `gh`)
5. Current codebase files

## Output Format

Return file paths + relevant excerpts for main agent to review.

### Scoring

| Score | Priority | Label |
|-------|----------|-------|
| 6+ | Critical | Most relevant |
| 4-5 | Important | Worth reading |
| 2-3 | Notable | Background context |
| 0-1 | Background | Low relevance |

## Rules

- Search only, never modify files
- Return concise summaries, not full file contents
- Score by: recency + type + impact
- Main agent decides what to read in full
