# AGENTS.md (Root)

## Principles
- Prioritize accuracy and reproducibility; never guess or silently fill in missing requirements. Explicitly state ambiguities and ask for clarification.
- Keep changes minimal in scope; do not mix unrelated file edits or formatting noise into a task.
- Never include secrets, credentials, or production configuration in code, logs, or test fixtures.

## Global Commands & Gates
- Follow package-level or CI definitions for global test, type-check, lint, and build gates.
- Explicitly state the blast radius and obtain approval before making breaking changes, schema migrations, or security boundary updates.

## Navigation (Progressive Disclosure)
- Refer to package- or service-level `AGENTS.md` files for local conventions.
- Refer to `docs/` for design documents, ADRs, and operational runbooks.
- Load specialized workflows and standard procedures on demand from `skills/` (or `SKILL.md` files).

## Escalation
- If you encounter contradictory specifications, unexpected failures in existing tests, or permission/environment constraints, report the situation clearly instead of embedding workarounds.