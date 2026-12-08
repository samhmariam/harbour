# ADR-0001: One repository for all v1 code

- **Status:** Proposed
- **Date:** 2026-12-08
- **Relates to:** INT-0001; Build plan to v1, step 2

## Context

v1 has two languages that share one domain model. The agent service, collectors and evals are Python. The owner and analyst portal is TypeScript. The contracts that cross between them (`Control`, `Check`, `Finding`, `Evidence`, `Recommendation`, `ReadinessReport`) are written once in Python, and the TypeScript types are generated from them (ADR-0004).

The build plan depends on that boundary holding:

- Step 4 (walking skeleton) exists to prove that contracts cross the Python/TypeScript boundary through generated types only.
- Step 10 enforces product rules across the whole codebase: every check maps to a catalogue requirement, every collector requests read-only scopes, and every prompt change carries eval results. A hook blocks any change that adds a write scope to the connector manifest.
- The control catalogue is versioned with the contracts. When Cyber Essentials changes each April, the catalogue diff, the checks that implement it and the portal that displays it must change together.

## Decision

All v1 code lives in one repository with this layout:

```
apps/agent-api        Python: workflow, model steps, API
apps/web              TypeScript: owner and analyst portal
packages/contracts    Pydantic models, control catalogue, generated JSON Schema and TS types
packages/collectors   Python: tenant, external-surface and questionnaire collectors
evals/                Golden tenants and the five eval layers
ops/                  Control bands, deploy and runbook configuration
```

A change to a contract and every consumer of that contract lands in one commit and passes one CI run.

## Alternatives considered

**Strongest rejected alternative: separate repositories, with `contracts` published as versioned Python and npm packages.**

This gives each team an independent release cadence and smaller CI runs. We rejected it because:

- Python and TypeScript types drift whenever a consumer pins an older contracts version. That drift is the exact failure step 4 is designed to rule out.
- A contract change would need coordinated releases across three repos instead of one reviewed commit.
- The step 10 hooks and REVIEW.md rules would have to be duplicated and kept in sync across repos. A missed copy is a gap in the read-only guarantee.
- v1 is built by one team. Independent release cadence solves a problem we do not have yet.

## Consequences

- CI runs two toolchains (ADR-0002, ADR-0003) and needs path filtering so a portal-only change does not run the full Python eval suite.
- There are two verify entry points, `make verify` and `pnpm verify`. CI must run both on any change to `packages/contracts`.
- Repository access is all-or-nothing. Anyone who can read the portal code can read the collectors and prompts. This is acceptable for one team; revisit it if external contributors or contractors join.
- If a later service line (continuous exposure management, incident response) needs a separate deploy or access boundary, splitting it out is a new ADR, not a default.
