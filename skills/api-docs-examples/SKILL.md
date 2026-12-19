---
name: api-docs-examples
description: "Document APIs with examples that actually run."
---

# Api Docs Examples

Document APIs with examples that actually run.

## Workflow

1. Give one complete request and response per endpoint.
2. Show error responses with the same care as success cases.
3. Use realistic but fake data; mark placeholders clearly.
4. State auth, rate limits, and pagination next to the example.
5. Run every example in CI or on a schedule so docs cannot rot.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Only publish examples, screenshots, and data you have rights to share; remove secrets and personal details first.
- Document what was actually done, with dates and versions, so results stay reproducible.
