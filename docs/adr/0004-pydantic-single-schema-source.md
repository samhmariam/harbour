# ADR-0004: Pydantic models are the single source for contracts

- **Status:** Proposed
- **Date:** 2026-12-08
- **Relates to:** ADR-0001; Build plan to v1, steps 2, 4, 6 and 8

## Context

The same data crosses several boundaries in v1:

- collectors produce `Finding` and `Evidence`;
- the model steps (prioritise, explain, draft fix, draft report) must return validated structured output, and nothing reaches the analyst queue unless it validates (step 6, rule 1);
- the API and the event stream carry these objects to the TypeScript portal;
- the control catalogue maps each Cyber Essentials requirement to its checks, evidence and remediation template.

If each boundary had its own hand-written definition, they would drift apart. The analyst could approve a draft whose shape the portal renders differently, and the grounding check (step 6, rule 2) could be checking a different shape from the one stored.

The workflow and the model steps are Python. We plan to use Pydantic AI, whose structured output is defined as Pydantic models.

## Decision

Hand-written Pydantic models in `packages/contracts` are the only definition of:

1. data that crosses a process or language boundary (API payloads, stream events, stored workflow state);
2. structured model outputs;
3. the control catalogue's structure. The catalogue content is versioned data files in `packages/contracts`, validated against these models.

From the models, CI generates JSON Schema and then TypeScript types. Both generated outputs are committed. CI regenerates them and fails if the result differs from what is committed. Generated files are never edited by hand; the `protect-generated` hook blocks it.

**Out of scope:** the database schema. The build plan does not choose a persistence layer, so this ADR makes no claim about where table definitions come from. That is a separate decision. If it chooses a different source for tables, the boundary between stored rows and these contracts must be explicit and tested.

## Alternatives considered

**Strongest rejected alternative: JSON Schema (or OpenAPI) as the language-neutral source, with both Pydantic models and TypeScript types generated from it.**

This treats Python and TypeScript equally and keeps the contract as plain data. We rejected it because:

- Validation logic lives in Python: cross-field checks, the rule that every finding ID the model cites must exist, and the rule that the model may only re-rank within a severity band. JSON Schema cannot express all of this, so generated Pydantic models would need hand-written additions, which brings back a second source.
- Pydantic AI defines structured output as Pydantic models. Generated models are harder to read and change than hand-written ones, and prompt and model changes are frequent (step 10).
- Committing the generated JSON Schema gives us most of the neutrality anyway: any other consumer can read it without Python.

## Consequences

- Python is upstream of TypeScript. A portal developer who needs a contract change makes it in Python.
- Generated TypeScript types are compile-time only. The browser gets no runtime validation from them. Stream events and API responses should be validated in the portal as well, either by generating runtime validators from the same JSON Schema or by trusting server-side validation explicitly. That choice belongs to step 8.
- Some Pydantic features have no exact JSON Schema equivalent (custom validators, some unions). Contract models must stay within what generates cleanly, and CI catches violations through the regenerate-and-compare check.
- The step 4 walking skeleton is the first proof that this pipeline works end to end.
- Workspace instructions from outside this repository that name a different schema source (for example, an ORM schema) do not apply here. This ADR governs.
