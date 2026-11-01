---
name: pr-consolidation-table
description: Create an on-demand consolidated markdown table of pull requests with title, author, state, category, source location, and line counts. Use only when a PR table or inventory is explicitly requested.
---

# PR Consolidation Table

Produce `03-pr-table.md` containing one row per PR, only when the user explicitly requests a PR table or inventory. Do not generate it as part of the default summary and full-report workflow.

## Procedure
1. Take the fetched PR data (and analyzer results for `needs_detail` PRs).
2. Assign each PR a category: feature, fix, refactor, infra, docs, deps, other.
3. Collapse changed files to the most meaningful common folder(s) for the "Source location" column.
4. Sort by merged date (newest first), then open PRs.
5. Fill the template in [references/table-template.md](./references/table-template.md).

## Rules
- Exactly one row per PR; none missing.
- PR number links to the PR url; location links to `https://github.com/{repo}/tree/{branch}/{path}`.
- Add the totals block at the top (total, merged, open, closed, contributors).
