# Artifact Authoring Rules

## Discovery

State confirmed needs, actors, terminology, scenarios, boundaries, assumptions, and questions. Keep implementation details out.

## Impact analysis

Describe As-Is behavior and blast radius with repository evidence. Mark inference and unknowns.

## Proposal

Explain why and what. Declare exact new or modified capability names. Keep technical implementation in design.

## Delta specs

- Describe externally observable behavior.
- Use SHALL or MUST for normative requirements.
- Use `### Requirement:` and exactly `#### Scenario:`.
- Give every requirement at least one WHEN/THEN scenario.
- Include normal, error, and boundary scenarios when applicable.
- For MODIFIED, include the full updated requirement block.
- For REMOVED, include reason and migration.
- Put `## Purpose` only in a new capability's delta.

## Design

Explain how, rationale, alternatives, As-Is/To-Be, flows, transaction boundaries, failure handling, compatibility, migration, deployment, rollback, and public testing seams. Resolve questions that would change tasks.

## Review

Treat `PENDING`, `CHANGES_REQUESTED`, and `APPROVED` as semantic states. File existence never implies approval.
