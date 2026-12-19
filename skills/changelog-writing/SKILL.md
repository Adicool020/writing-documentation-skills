---
name: changelog-writing
description: "Write changelogs users can act on."
---

# Changelog Writing

Write changelogs users can act on.

## Workflow

1. Group by added, changed, fixed, and removed.
2. Describe user impact first, implementation detail second.
3. Call out breaking changes with migration steps.
4. Link each entry to its issue or pull request.
5. Never copy commit messages verbatim as release notes.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Only publish examples, screenshots, and data you have rights to share; remove secrets and personal details first.
- Document what was actually done, with dates and versions, so results stay reproducible.
