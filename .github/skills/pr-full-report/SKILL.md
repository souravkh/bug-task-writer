---
name: pr-full-report
description: Write a full narrative markdown report of pull requests over a period, covering themes, per-developer contributions, code hot spots, risks and open work. Use after the PR summary; a standalone table is optional.
---

# Full Report

Produce `02-full-report.md`, a complete report that builds on the fetched PR data and `01-summary.md`. Do not require or generate a standalone PR table.

## Procedure
1. Open with an executive overview (3-5 sentences) of what the period achieved.
2. For each major theme: what changed, why (from linked issues/PR bodies), PRs, devs, files/folders touched, and impact.
3. Add per-developer contributions, code hot spots (top folders by lines changed), risks, and open work.
4. Fill [references/report-template.md](./references/report-template.md).

## Rules
- Narrative but factual; every claim traceable to a PR number.
- State uncertainty where analyzer confidence is low.
- Link back to the summary. Add a link to the PR table only if the user explicitly requested one and it was generated.
