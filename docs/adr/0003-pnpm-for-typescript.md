# ADR-0003: pnpm manages TypeScript dependencies and the workspace

- **Status:** Proposed
- **Date:** 2026-12-08
- **Relates to:** ADR-0001, ADR-0004; Build plan to v1, steps 2, 8 and 9

## Context

v1 has one TypeScript application, the owner and analyst portal in `apps/web`. It consumes TypeScript types generated from `packages/contracts` (ADR-0004).

The npm ecosystem is the most frequent target of dependency supply-chain attacks: typosquats, hijacked maintainer accounts and malicious install scripts. The portal shows customers' security gaps and handles evidence sharing, so a malicious package in the browser bundle or the build would expose data the intent classes as high risk. Step 9 requires us to pin and scan every dependency.

With only one TypeScript app, workspace features alone would not justify adding a tool. The case rests on supply-chain controls.

## Decision

Use pnpm, with a `pnpm-workspace.yaml` at the repo root and a committed `pnpm-lock.yaml`. Configure:

- dependency install scripts off by default; packages that need them are listed explicitly;
- a minimum release age for new package versions, so freshly published (and possibly hijacked) versions are not installed straight away;
- `--frozen-lockfile` in CI.

The pnpm version is pinned through the `packageManager` field in the root `package.json`.

## Alternatives considered

**Strongest rejected alternative: npm workspaces.**

npm ships with Node, so it adds no tool, and its workspaces cover one app plus a generated-types package. We rejected it because:

- npm runs dependency install scripts by default, and it lets code import packages it never declared (phantom dependencies) because of its flat `node_modules`. pnpm's strict layout makes undeclared imports fail.
- npm has no built-in setting to refuse newly published versions.

Bun was also considered. It is fast, but its lockfile and install model are less settled, and it adds a runtime the portal does not otherwise need.

## Consequences

- Undeclared imports fail at build time. Some third-party packages that assume a flat `node_modules` may need explicit configuration.
- Each package that genuinely needs an install script must be allowlisted in review, which gives the reviewer a clear point to check it.
- The minimum release age delays urgent security patches. A documented override exists for those, and the override is visible in the diff.
- Developers need pnpm, installed through Corepack or the step 2 harness.
