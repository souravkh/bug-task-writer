---
name: pr-major-additions-summary
description: Write a concise, bullet-wise summary of major additions and work across pull requests, with PR numbers, developers and code locations. Use as the summary step in the PR reporting workflow.
---

# Major Additions Summary

Produce `01-summary.md`: short, scannable, bullet-wise. Use the fetched PR data directly; a standalone PR table is not required.

## Procedure
1. Group related PRs into themes (shared issue, folder, or goal). One theme = one bullet group.
2. Rank themes by impact (new capability > behavior change > fixes > chores).
3. Write each bullet as: **what was added/done** (plain language) + PR refs + dev(s) + location.
4. Fill [references/summary-template.md](./references/summary-template.md).

## Rules
- Max 7 bullets under "Major additions"; push the rest to "Other changes".
- One line per bullet; no paragraphs.
- Mention breaking changes or migrations under "Risks / Watch-outs" only if present in the data.
