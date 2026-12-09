# AGENTS.md

## Architecture
- Layers: `domain/` (pure business logic), `usecase/`, `infra/` (DB, external I/O, APIs), `interface/` (HTTP, CLI, UI).
- Dependency direction: Outer layers (`infra`, `interface`) depend on inner layers (`domain`), never the reverse.

## Commands
- Setup: [setup command]
- Test (unit): [unit test command]
- Test (integration): [integration test command]
- Check (type/lint/fmt): [combined check command]

## Coding Standards
- Extract new logic into pure functions whenever possible; do not bury logic inside I/O boundaries.
- Never swallow errors; classify and propagate them appropriately as domain or infrastructure errors.
- Pass configuration values and environment-specific paths through the config layer rather than hardcoding them.

## Boundaries & Approval
- Allowed scope: Target modules and their corresponding tests.
- Requires confirmation before acting: Database schema changes, auth/permission modifications, breaking API changes, and adding external packages.

## References
- Refer to `docs/` for detailed specifications and architectural decisions as needed.