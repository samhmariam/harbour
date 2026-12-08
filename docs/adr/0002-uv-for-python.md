# ADR-0002: uv manages Python versions, dependencies and the workspace

- **Status:** Proposed
- **Date:** 2026-12-08
- **Relates to:** ADR-0001; Build plan to v1, steps 2 and 9

## Context

The monorepo (ADR-0001) holds three Python packages: `apps/agent-api`, `packages/contracts` and `packages/collectors`, plus the Python code in `evals/`. They must resolve to one consistent set of dependencies, because the agent service imports both contracts and collectors.

Step 9 requires us to pin and scan every dependency and publish an SBOM. The service holds read access to many small firms' tenants, so a compromised dependency is a direct route to customer data. The lockfile is therefore a security control, not only a convenience.

Some dependencies are reused third-party assessment tools. ScubaGoggles is a Python package. ScubaGear and Maester are PowerShell.

## Decision

Use uv for:

- the Python version, pinned in `.python-version`;
- a uv workspace at the repo root that contains the Python packages;
- one `uv.lock` with hashes, committed;
- running tools in CI and on laptops (`uv run`, `uv sync --locked`).

CI fails if `uv.lock` is out of date with any `pyproject.toml`.

Project metadata stays in standard `pyproject.toml` (PEP 621), so the code does not depend on uv-specific configuration.

## Alternatives considered

**Strongest rejected alternative: Poetry.**

Poetry is mature, widely known and also produces a hashed lockfile. We rejected it because:

- Its multi-package monorepo support relies on path dependencies or plugins, not a native workspace with one shared lockfile.
- It does not manage the Python interpreter itself, so laptops and CI need a second tool (pyenv or similar) to agree on the version.
- Dependency resolution is much slower, which matters when CI resolves on every contracts change.

pip with pip-tools was also considered. It pins well but has no workspace concept, so each package would carry its own lock and they could disagree.

## Consequences

- One lockfile feeds the dependency scanner and the SBOM for all Python code.
- uv does not cover the PowerShell tools. ScubaGear and Maester are pinned by version in the sandboxed worker's container image, and that image is scanned separately (step 9).
- uv comes from a single commercial vendor. Because metadata is standard `pyproject.toml`, switching to another tool is a contained change: regenerate the lock and update CI commands.
- Developers need uv installed. The step 2 harness installs it; nothing else in the Python toolchain is required on a laptop.
